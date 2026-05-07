<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Card 1: Budget Slider -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget') }}</h3>
        </div>
        <div class="budget-display">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        <input
          type="range"
          min="0"
          max="20000"
          step="500"
          v-model.number="budget"
          class="budget-slider"
        />
        <p class="budget-helper">{{ t('restocking.budgetHelper') }}</p>
        <div class="budget-stats">
          <div :class="['tile', { 'over-budget': totalCost > budget }]">
            <div class="tile-label">{{ t('restocking.totalCost') }}</div>
            <div :class="['value', totalCost > budget ? 'over-budget' : 'info-color']">
              {{ currencySymbol }}{{ totalCost.toLocaleString() }}
            </div>
          </div>
          <div class="tile">
            <div class="tile-label">{{ t('restocking.budgetRemaining') }}</div>
            <div class="value success-color">{{ currencySymbol }}{{ budgetRemaining.toLocaleString() }}</div>
          </div>
        </div>
      </div>

      <!-- Card 2: Recommendations -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedItems') }}</h3>
          <span class="count-chip">{{ t('restocking.itemsSelected', { count: recommendations.length }) }}</span>
        </div>
        <div v-if="recommendations.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.category') }}</th>
                <th>{{ t('restocking.table.currentDemand') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.restockQty') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineCost') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="r in recommendations" :key="r.sku">
                <td><strong>{{ r.sku }}</strong></td>
                <td>{{ r.name }}</td>
                <td>{{ r.category }}</td>
                <td>{{ r.current_demand }}</td>
                <td><strong>{{ r.forecasted_demand }}</strong></td>
                <td>
                  <span :class="['badge', r.trend]">{{ t('trends.' + r.trend) }}</span>
                </td>
                <td>{{ r.restockQty }}</td>
                <td>{{ currencySymbol }}{{ r.unit_cost.toLocaleString() }}</td>
                <td><strong>{{ currencySymbol }}{{ r.lineCost.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Action Bar -->
      <div class="action-bar">
        <div v-if="lastSubmitted" class="success-banner">
          <strong>{{ t('restocking.orderPlaced') }}</strong> —
          {{ lastSubmitted.order_number }},
          {{ currencySymbol }}{{ lastSubmitted.total_value.toLocaleString() }},
          {{ t('orders.leadTimeDays', { days: lastSubmitted.lead_time_days }) }},
          {{ formatDate(lastSubmitted.expected_delivery) }}
          <div style="margin-top: 0.75rem;">
            <router-link to="/orders" class="btn-secondary">{{ t('restocking.viewInOrders') }}</router-link>
          </div>
        </div>
        <button
          class="btn-primary"
          :disabled="submitting || recommendations.length === 0"
          @click="placeOrder"
        >
          {{ submitting ? t('restocking.placing') : t('restocking.placeOrder') }}
        </button>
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
    const { t, currentCurrency, currentLocale } = useI18n()

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const forecasts = ref([])
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(10000)
    const submitting = ref(false)
    const lastSubmitted = ref(null)

    const loadForecasts = async () => {
      loading.value = true
      error.value = null
      try {
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const recommendations = computed(() => {
      const trendWeight = { increasing: 1.5, stable: 1.0, decreasing: 0.5 }

      // Build candidates with positive demand gap only
      const candidates = forecasts.value
        .filter(f => f.forecasted_demand > f.current_demand)
        .map(f => {
          const gap = f.forecasted_demand - f.current_demand
          const weight = trendWeight[f.trend] ?? 1.0
          const score = gap * weight
          const restockQty = gap
          const lineCost = restockQty * f.unit_cost
          return {
            sku: f.item_sku,
            name: f.item_name,
            category: f.category,
            current_demand: f.current_demand,
            forecasted_demand: f.forecasted_demand,
            trend: f.trend,
            restockQty,
            unit_cost: f.unit_cost,
            lineCost,
            score
          }
        })
        .sort((a, b) => b.score - a.score)

      // Greedy selection: include if line cost fits remaining budget
      let remaining = budget.value
      const selected = []
      for (const item of candidates) {
        if (item.lineCost <= remaining) {
          selected.push(item)
          remaining -= item.lineCost
        }
      }
      return selected
    })

    const totalCost = computed(() => {
      const sum = recommendations.value.reduce((acc, r) => acc + r.lineCost, 0)
      return Math.round(sum * 100) / 100
    })

    const budgetRemaining = computed(() => {
      return Math.max(0, budget.value - totalCost.value)
    })

    const formatDate = (dateString) => {
      const locale = currentLocale.value === 'ja' ? 'ja-JP' : 'en-US'
      const d = new Date(dateString)
      if (isNaN(d.getTime())) return dateString
      return d.toLocaleDateString(locale, { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const placeOrder = async () => {
      if (recommendations.value.length === 0) return
      submitting.value = true
      try {
        const payload = {
          items: recommendations.value.map(r => ({
            sku: r.sku,
            name: r.name,
            quantity: r.restockQty,
            unit_cost: r.unit_cost,
            category: r.category
          })),
          budget: budget.value
        }
        lastSubmitted.value = await api.submitRestockingOrder(payload)
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadForecasts())

    return {
      t,
      currencySymbol,
      forecasts,
      loading,
      error,
      budget,
      submitting,
      lastSubmitted,
      recommendations,
      totalCost,
      budgetRemaining,
      formatDate,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-display {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  text-align: center;
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 0 0 2px #2563eb;
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 0 0 2px #2563eb;
}

.budget-slider::-webkit-slider-runnable-track {
  background: linear-gradient(to right, #2563eb 0%, #2563eb calc(var(--val, 50%) * 1%), #e2e8f0 calc(var(--val, 50%) * 1%), #e2e8f0 100%);
  height: 6px;
  border-radius: 3px;
}

.budget-slider::-moz-range-track {
  background: #e2e8f0;
  height: 6px;
  border-radius: 3px;
}

.budget-helper {
  font-size: 0.85rem;
  font-style: italic;
  color: #64748b;
  text-align: center;
  margin-top: 0.75rem;
}

.budget-stats {
  display: flex;
  gap: 1rem;
  margin-top: 1.5rem;
}

.budget-stats .tile {
  flex: 1;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
}

.tile-label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
}

.tile .value {
  font-size: 1.5rem;
  font-weight: 700;
}

.tile .value.info-color {
  color: #2563eb;
}

.tile .value.over-budget {
  color: #dc2626;
}

.tile .value.success-color {
  color: #059669;
}

.count-chip {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: #eff6ff;
  color: #1e40af;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 600;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
  font-size: 0.95rem;
}

.action-bar {
  text-align: center;
  margin-top: 2rem;
  padding: 1.5rem;
}

.action-bar .btn-primary {
  background: #2563eb;
  color: white;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  border: none;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s ease;
}

.action-bar .btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.action-bar .btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  display: inline-block;
  padding: 0.5rem 1.25rem;
  border-radius: 8px;
  border: 1.5px solid #2563eb;
  color: #2563eb;
  background: transparent;
  font-weight: 600;
  font-size: 0.9rem;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: #eff6ff;
}

.success-banner {
  background: #d1fae5;
  border-left: 4px solid #059669;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  color: #065f46;
  text-align: left;
}
</style>
