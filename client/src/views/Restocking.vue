<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Review demand forecasts and inventory levels to build an optimized restocking order within your budget.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else-if="orderSubmitted" class="card success-state">
      <div class="success-icon">&#10003;</div>
      <h3>Order Submitted</h3>
      <p>Your restocking order has been submitted and is now Processing.</p>
      <p>View it in the <router-link to="/orders">Orders tab</router-link> under "Restocking Orders".</p>
      <button class="place-order-btn" @click="resetForm">Submit Another Order</button>
    </div>
    <div v-else>
      <!-- Budget Section -->
      <div class="card budget-section">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="budget-controls">
          <label class="budget-label">Order Budget</label>
          <input
            type="range"
            min="0"
            max="500000"
            step="5000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="budget-display">
            <span class="budget-amount">{{ formatCurrency(budget) }}</span>
            <span
              class="budget-remaining"
              :class="{ 'over-budget-text': remainingBudget < 0 }"
            >
              Remaining: {{ formatCurrency(remainingBudget) }}
              <span v-if="remainingBudget < 0" class="budget-warning">Over budget</span>
            </span>
          </div>
        </div>
      </div>

      <!-- Recommendation Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Recommendations</h3>
          <span class="card-subtitle">Ranked by urgency — items below reorder point and high demand first</span>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Select</th>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>On Hand</th>
                <th>Reorder Point</th>
                <th>Gap</th>
                <th>Forecast</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="recommendedItems.length === 0">
                <td colspan="11" class="empty-state">
                  No items match the current filters. Try adjusting warehouse or category filters.
                </td>
              </tr>
              <tr
                v-for="item in recommendedItems"
                :key="item.sku"
                :class="{ 'row-selected': item.selected }"
              >
                <td>
                  <input
                    type="checkbox"
                    v-model="item.selected"
                    :disabled="!item.selected && item.qty * item.unitCost > remainingBudget"
                  />
                </td>
                <td><strong>{{ item.name }}</strong></td>
                <td class="sku-cell">{{ item.sku }}</td>
                <td>
                  <span :class="['badge', trendBadgeClass(item.trend)]">
                    {{ item.trend }}
                  </span>
                </td>
                <td>{{ item.quantityOnHand.toLocaleString() }}</td>
                <td>{{ item.reorderPoint.toLocaleString() }}</td>
                <td :class="{ 'gap-danger': item.gap > 0 }">
                  {{ item.gap > 0 ? item.gap.toLocaleString() : '0' }}
                </td>
                <td>{{ item.forecastedDemand.toLocaleString() }}</td>
                <td>
                  <input
                    type="number"
                    v-model.number="item.qty"
                    min="1"
                    class="qty-input"
                  />
                </td>
                <td>{{ formatCurrency(item.unitCost) }}</td>
                <td class="subtotal-cell">{{ formatCurrency(item.qty * item.unitCost) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Summary Bar -->
      <div class="summary-bar" :class="{ 'over-budget': remainingBudget < 0 }">
        <div class="summary-stats">
          <div class="summary-stat">
            <span class="summary-stat-value">{{ selectedCount }}</span>
            <span class="summary-stat-label">items selected</span>
          </div>
          <div class="summary-divider"></div>
          <div class="summary-stat">
            <span class="summary-stat-label">Total:</span>
            <span class="summary-stat-value">{{ formatCurrency(totalSelected) }}</span>
          </div>
          <div class="summary-divider"></div>
          <div class="summary-stat">
            <span class="summary-stat-label">Remaining budget:</span>
            <span
              class="summary-stat-value"
              :class="remainingBudget >= 0 ? 'remaining-positive' : 'remaining-negative'"
            >
              {{ formatCurrency(remainingBudget) }}
            </span>
          </div>
        </div>
        <div class="summary-actions">
          <div v-if="submitError" class="submit-error">{{ submitError }}</div>
          <button
            class="place-order-btn"
            :disabled="selectedCount === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const router = useRouter()
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(false)
    const error = ref(null)
    const budget = ref(100000)
    const recommendedItems = ref([])
    const orderSubmitted = ref(false)
    const submitError = ref(null)
    const submitting = ref(false)

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const formatCurrency = (value) => {
      if (currentCurrency.value === 'JPY') {
        return '¥' + Math.round(value).toLocaleString()
      }
      return '$' + value.toLocaleString('en-US', {
        minimumFractionDigits: 0,
        maximumFractionDigits: 0
      })
    }

    const trendBadgeClass = (trend) => {
      if (trend === 'increasing') return 'increasing'
      if (trend === 'stable') return 'stable'
      return 'decreasing'
    }

    const totalSelected = computed(() => {
      if (!recommendedItems.value.length) return 0
      return recommendedItems.value
        .filter(i => i.selected)
        .reduce((sum, i) => sum + (i.qty * i.unitCost), 0)
    })

    const remainingBudget = computed(() => {
      return budget.value - totalSelected.value
    })

    const selectedCount = computed(() => {
      return recommendedItems.value.filter(i => i.selected).length
    })

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const filters = getCurrentFilters()
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({ warehouse: filters.warehouse, category: filters.category })
        ])

        // Build a lookup map from inventory by SKU
        const inventoryBySku = {}
        inventoryData.forEach(item => {
          inventoryBySku[item.sku] = item
        })

        // Join forecasts with inventory on SKU
        const joined = []
        forecastsData.forEach(forecast => {
          const inventoryItem = inventoryBySku[forecast.item_sku]
          if (!inventoryItem) return

          const gap = Math.max(0, inventoryItem.reorder_point - inventoryItem.quantity_on_hand)
          const qty = Math.max(
            Math.max(gap, forecast.forecasted_demand),
            1
          )
          const selected =
            (inventoryItem.reorder_point - inventoryItem.quantity_on_hand) > 0 ||
            forecast.forecasted_demand > forecast.current_demand

          joined.push({
            sku: forecast.item_sku,
            name: forecast.item_name,
            trend: forecast.trend,
            currentDemand: forecast.current_demand,
            forecastedDemand: forecast.forecasted_demand,
            unitCost: inventoryItem.unit_cost,
            quantityOnHand: inventoryItem.quantity_on_hand,
            reorderPoint: inventoryItem.reorder_point,
            warehouse: inventoryItem.warehouse,
            category: inventoryItem.category,
            gap,
            qty,
            selected
          })
        })

        // Sort: increasing trend first, then by gap descending, then alphabetically
        joined.sort((a, b) => {
          const trendOrder = { increasing: 0, stable: 1, decreasing: 2 }
          const trendDiff = (trendOrder[a.trend] ?? 1) - (trendOrder[b.trend] ?? 1)
          if (trendDiff !== 0) return trendDiff
          if (b.gap !== a.gap) return b.gap - a.gap
          return a.name.localeCompare(b.name)
        })

        recommendedItems.value = joined
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      const selectedItems = recommendedItems.value.filter(i => i.selected)
      if (!selectedItems.length) return

      submitting.value = true
      submitError.value = null
      try {
        const warehouseCounts = {}
        const categoryCounts = {}
        selectedItems.forEach(i => {
          warehouseCounts[i.warehouse] = (warehouseCounts[i.warehouse] || 0) + 1
          categoryCounts[i.category] = (categoryCounts[i.category] || 0) + 1
        })
        const warehouse = Object.entries(warehouseCounts).sort((a, b) => b[1] - a[1])[0][0]
        const category = Object.entries(categoryCounts).sort((a, b) => b[1] - a[1])[0][0]

        const payload = {
          items: selectedItems.map(i => ({
            sku: i.sku,
            name: i.name,
            quantity: i.qty,
            unit_price: i.unitCost
          })),
          warehouse,
          category
        }

        await api.submitRestockingOrder(payload)
        orderSubmitted.value = true
      } catch (err) {
        submitError.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    const resetForm = () => {
      orderSubmitted.value = false
      submitError.value = null
      loadData()
    }

    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      recommendedItems,
      totalSelected,
      remainingBudget,
      selectedCount,
      orderSubmitted,
      submitError,
      submitting,
      placeOrder,
      resetForm,
      currencySymbol,
      formatCurrency,
      trendBadgeClass
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* Budget Section */
.budget-section {
  margin-bottom: 1.25rem;
}

.budget-controls {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-display {
  display: flex;
  align-items: baseline;
  gap: 1.5rem;
}

.budget-amount {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-remaining {
  font-size: 0.938rem;
  font-weight: 500;
  color: #64748b;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.over-budget-text {
  color: #dc2626;
}

.budget-warning {
  background: #fef2f2;
  color: #991b1b;
  border: 1px solid #fecaca;
  border-radius: 4px;
  padding: 0.125rem 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Card subtitle */
.card-subtitle {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 400;
}

/* Table overrides */
.sku-cell {
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.813rem;
  color: #475569;
}

.gap-danger {
  color: #dc2626;
  font-weight: 600;
}

.subtotal-cell {
  font-weight: 600;
  color: #0f172a;
}

.row-selected {
  background: #f0f7ff !important;
}

.row-selected:hover {
  background: #e8f2ff !important;
}

.qty-input {
  width: 80px;
  padding: 0.375rem 0.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #0f172a;
  background: white;
  transition: border-color 0.15s ease;
  text-align: right;
}

.qty-input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.empty-state {
  text-align: center;
  color: #64748b;
  padding: 3rem !important;
  font-style: italic;
}

/* Summary Bar */
.summary-bar {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1.25rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  margin-top: 0.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: border-color 0.2s ease;
}

.summary-bar.over-budget {
  border-color: #fca5a5;
  background: #fff5f5;
}

.summary-stats {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.summary-stat {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.summary-stat-label {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.summary-stat-value {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.summary-divider {
  width: 1px;
  height: 24px;
  background: #e2e8f0;
  flex-shrink: 0;
}

.remaining-positive {
  color: #059669;
}

.remaining-negative {
  color: #dc2626;
}

.summary-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-shrink: 0;
}

.submit-error {
  font-size: 0.813rem;
  color: #dc2626;
  max-width: 300px;
}

/* Place Order Button */
.place-order-btn {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  box-shadow: none;
}

/* Success State */
.success-state {
  text-align: center;
  padding: 3rem 2rem;
}

.success-icon {
  width: 64px;
  height: 64px;
  background: #d1fae5;
  color: #059669;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  font-weight: 700;
  margin: 0 auto 1.5rem;
}

.success-state h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.75rem;
}

.success-state p {
  color: #64748b;
  font-size: 0.938rem;
  margin-bottom: 0.5rem;
}

.success-state a {
  color: #2563eb;
  text-decoration: underline;
}

.success-state .place-order-btn {
  margin-top: 2rem;
}
</style>
