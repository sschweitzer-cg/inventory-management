<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budget') }}</h3>
      </div>
      <div class="budget-slider">
        <input
          type="range"
          min="0"
          max="100000"
          step="100"
          v-model.number="budget"
          class="slider"
        />
      </div>
      <div class="budget-stats">
        <div class="budget-stat">
          <div class="budget-stat-label">{{ t('restocking.budget') }}</div>
          <div class="budget-stat-value">{{ formatCurrency(budget) }}</div>
        </div>
        <div class="budget-stat">
          <div class="budget-stat-label">{{ t('restocking.budgetUsed') }}</div>
          <div class="budget-stat-value">{{ formatCurrency(totalUsed) }}</div>
        </div>
        <div class="budget-stat">
          <div class="budget-stat-label">{{ t('restocking.budgetRemaining') }}</div>
          <div class="budget-stat-value">{{ formatCurrency(budget - totalUsed) }}</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
        <span class="badge info">{{ includedCount }} items within budget</span>
      </div>

      <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else>
        <div v-if="recommendations.length === 0" class="loading">
          {{ t('restocking.noItems') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.columns.sku') }}</th>
                <th>{{ t('restocking.columns.name') }}</th>
                <th>{{ t('restocking.columns.trend') }}</th>
                <th>{{ t('restocking.columns.currentDemand') }}</th>
                <th>{{ t('restocking.columns.forecastedDemand') }}</th>
                <th>{{ t('restocking.columns.orderQty') }}</th>
                <th>{{ t('restocking.columns.unitCost') }}</th>
                <th>{{ t('restocking.columns.lineTotal') }}</th>
                <th>{{ t('restocking.columns.included') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :style="item.included
                  ? { background: '#f0fdf4' }
                  : (!item.costUnknown ? { color: '#94a3b8' } : {})"
              >
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.current_demand }}</td>
                <td><strong>{{ item.forecasted_demand }}</strong></td>
                <td>{{ item.orderQty }}</td>
                <td>
                  <span v-if="item.costUnknown">—</span>
                  <span v-else>{{ formatCurrency(item.unit_cost) }}</span>
                </td>
                <td>
                  <span v-if="item.costUnknown">—</span>
                  <span v-else>{{ formatCurrency(item.lineTotal) }}</span>
                </td>
                <td>
                  <span v-if="item.included" style="color: #059669; font-weight: 600;">Yes</span>
                  <span v-else-if="item.costUnknown">—</span>
                  <span v-else style="color: #94a3b8;">No</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="place-order-section">
          <div v-if="submitSuccess" class="success-message">
            {{ t('restocking.orderPlaced') }}
          </div>
          <div v-if="error && submitting === false && !loading" class="error">{{ error }}</div>
          <button
            class="btn-primary"
            :disabled="includedCount === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>
    </div>

    <div class="card" style="margin-top: 1.5rem">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.submittedOrders.title') }}</h3>
      </div>
      <div v-if="submittedOrders.length === 0" class="loading">
        {{ t('restocking.submittedOrders.noOrders') }}
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>{{ t('restocking.submittedOrders.id') }}</th>
              <th>{{ t('restocking.submittedOrders.submittedDate') }}</th>
              <th>{{ t('restocking.submittedOrders.deliveryDate') }}</th>
              <th>{{ t('restocking.submittedOrders.lines') }}</th>
              <th>{{ t('restocking.submittedOrders.budgetUsed') }}</th>
              <th>{{ t('restocking.submittedOrders.status') }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="order in submittedOrders" :key="order.id">
              <td><strong>{{ order.id }}</strong></td>
              <td>{{ new Date(order.submitted_date).toLocaleDateString() }}</td>
              <td>{{ new Date(order.expected_delivery_date).toLocaleDateString() }}</td>
              <td>{{ order.lines.length }}</td>
              <td><strong>{{ formatCurrency(order.budget_used) }}</strong></td>
              <td><span class="badge info">{{ order.status }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const budget = ref(10000)
    const demandItems = ref([])
    const submittedOrders = ref([])
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const submitSuccess = ref(false)

    const trendPriority = { increasing: 1, stable: 2, decreasing: 3 }

    const recommendations = computed(() => {
      const eligible = demandItems.value
        .map(item => {
          const orderQty = Math.max(0, item.forecasted_demand - item.current_demand)
          return { ...item, orderQty }
        })
        .filter(item => item.orderQty > 0)

      eligible.sort((a, b) => {
        const pa = trendPriority[a.trend] || 99
        const pb = trendPriority[b.trend] || 99
        if (pa !== pb) return pa - pb
        const gapA = a.forecasted_demand - a.current_demand
        const gapB = b.forecasted_demand - b.current_demand
        return gapB - gapA
      })

      let remaining = budget.value
      return eligible.map(item => {
        if (item.unit_cost === null) {
          return { ...item, lineTotal: null, included: false, costUnknown: true }
        }
        const lineTotal = item.orderQty * item.unit_cost
        if (lineTotal <= remaining) {
          remaining -= lineTotal
          return { ...item, lineTotal, included: true, costUnknown: false }
        }
        return { ...item, lineTotal, included: false, costUnknown: false }
      })
    })

    const totalUsed = computed(() => {
      return recommendations.value
        .filter(i => i.included)
        .reduce((sum, i) => sum + i.lineTotal, 0)
    })

    const includedCount = computed(() => {
      return recommendations.value.filter(i => i.included).length
    })

    const formatCurrency = (value) => {
      if (value === null || value === undefined) return '—'
      return value.toLocaleString('en-US', {
        style: 'currency',
        currency: 'USD',
        maximumFractionDigits: 0
      })
    }

    const placeOrder = async () => {
      submitting.value = true
      submitSuccess.value = false
      try {
        const lines = recommendations.value
          .filter(i => i.included)
          .map(i => ({
            item_sku: i.item_sku,
            item_name: i.item_name,
            quantity: i.orderQty,
            unit_cost: i.unit_cost,
            line_total: i.lineTotal
          }))
        const order = await api.submitRestockingOrder({ budget_used: totalUsed.value, lines })
        submittedOrders.value.unshift(order)
        submitSuccess.value = true
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(async () => {
      loading.value = true
      error.value = null
      try {
        const [demandData, ordersData] = await Promise.all([
          api.getEnrichedDemand(),
          api.getRestockingOrders()
        ])
        demandItems.value = demandData
        submittedOrders.value = ordersData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    })

    return {
      t,
      budget,
      demandItems,
      submittedOrders,
      loading,
      error,
      submitting,
      submitSuccess,
      recommendations,
      totalUsed,
      includedCount,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.page-header {
  margin-bottom: 2rem;
}

.page-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 0.5rem 0;
}

.page-header p {
  color: #64748b;
  margin: 0;
}

.budget-slider {
  margin-bottom: 1.5rem;
}

.slider {
  width: 100%;
  accent-color: #2563eb;
}

.budget-stats {
  display: flex;
  gap: 2rem;
}

.budget-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.budget-stat-label {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.place-order-section {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
  margin-top: 1rem;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.625rem 1.25rem;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}

.success-message {
  color: #059669;
  font-weight: 500;
  font-size: 0.875rem;
}
</style>
