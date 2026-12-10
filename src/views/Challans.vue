<template>
  <div class="card max-w-full overflow-x-clip !p-4 md:!p-6">
    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
      <h1 class="mb-0 text-xl md:text-2xl">Delivery Challans</h1>
      <p v-if="total" class="empty m-0">Showing {{ challans.length }} of {{ total }}</p>
    </div>
    <div class="toolbar flex-col sm:flex-row items-stretch sm:items-center">
      <input
        v-model="search"
        class="input w-full min-w-0 flex-1"
        placeholder="Search challan no / DC no / GSTIN..."
        @input="onSearchInput"
      />
      <div class="w-full sm:w-64">
        <SearchableMultiSelect
          v-model="companyIds"
          placeholder="All companies"
          search-placeholder="Search companies..."
          :load-options="loadCompanyOptions"
          :option-label="(c) => `${c.code} — ${c.name}`"
        />
      </div>
      <div class="w-full sm:w-64">
        <SearchableMultiSelect
          v-model="customerIds"
          placeholder="All customers"
          search-placeholder="Search customers..."
          :load-options="loadCustomerOptions"
          option-label="name"
        />
      </div>
      <select
        v-model="billedFilter"
        class="select w-full sm:w-auto sm:min-w-[130px]"
        aria-label="Filter by billed status"
        @change="onBilledFilterChange"
      >
        <option value="">All status</option>
        <option value="true">Billed</option>
        <option value="false">Unbilled</option>
      </select>
      <button
        v-if="hasActiveFilters"
        type="button"
        class="btn secondary w-full sm:w-auto justify-center"
        @click="clearFilters"
      >
        Clear filters
      </button>
      <router-link class="btn w-full sm:w-auto justify-center" to="/challans/new">+ New Challan</router-link>
    </div>
    <p v-if="error" class="error">{{ error }}</p>

    <!-- Mobile cards -->
    <div class="md:hidden space-y-3">
      <article
        v-for="c in challans"
        :key="c._id"
        class="rounded-lg border border-slate-200 bg-slate-50/80 p-3"
      >
        <div class="flex items-start justify-between gap-3 mb-2">
          <div class="min-w-0">
            <p class="m-0 font-semibold text-slate-800 break-all">
              {{ formatChallanNo(c.company?.code, c.challanNo) }}
            </p>
            <p class="m-0 mt-0.5 text-xs text-slate-500">
              {{ c.company?.code || '—' }} · {{ formatDate(c.date) }}
            </p>
          </div>
          <label class="shrink-0 flex items-center gap-1.5 text-xs text-slate-600">
            <input
              type="checkbox"
              class="size-4"
              :checked="Boolean(c.billed)"
              :disabled="savingBilledId === c._id"
              :aria-label="`Mark challan ${formatChallanNo(c.company?.code, c.challanNo)} billed`"
              @change="toggleBilled(c, $event)"
            />
            Billed
          </label>
        </div>
        <p class="m-0 mb-3 text-sm text-slate-700 break-words">
          {{ c.customer?.name || '—' }}
          <span class="text-slate-400"> · {{ c.lines?.length || 0 }} lines</span>
        </p>
        <div class="actions">
          <button type="button" class="btn secondary flex-1 justify-center" @click="download(c)">View PDF</button>
          <router-link class="btn secondary flex-1 justify-center" :to="`/challans/${c._id}`">Edit</router-link>
          <button type="button" class="btn danger" @click="remove(c._id)">Delete</button>
        </div>
      </article>
    </div>

    <!-- Desktop table -->
    <div class="hidden md:block overflow-x-auto -mx-1 px-1">
      <table class="min-w-[720px]">
        <thead>
          <tr>
            <th>Company</th>
            <th>No.</th>
            <th>Date</th>
            <th>Customer</th>
            <th>Lines</th>
            <th>Billed</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="c in challans" :key="c._id">
            <td>{{ c.company?.code || '—' }}</td>
            <td>{{ formatChallanNo(c.company?.code, c.challanNo) }}</td>
            <td>{{ formatDate(c.date) }}</td>
            <td class="max-w-[240px] break-words">{{ c.customer?.name || '—' }}</td>
            <td>{{ c.lines?.length || 0 }}</td>
            <td>
              <input
                type="checkbox"
                class="align-middle"
                :checked="Boolean(c.billed)"
                :disabled="savingBilledId === c._id"
                :aria-label="`Mark challan ${formatChallanNo(c.company?.code, c.challanNo)} billed`"
                @change="toggleBilled(c, $event)"
              />
            </td>
            <td class="actions">
              <button type="button" class="btn secondary" @click="download(c)">View PDF</button>
              <router-link class="btn secondary" :to="`/challans/${c._id}`">Edit</router-link>
              <button type="button" class="btn danger" @click="remove(c._id)">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <p v-if="!challans.length && !loading" class="empty">No challans yet.</p>
    <p v-if="loading" class="empty mt-3">Loading…</p>
    <div ref="sentinel" class="h-4" aria-hidden="true" />
  </div>
</template>

<script setup>
import { computed, nextTick, onActivated, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import SearchableMultiSelect from '../components/SearchableMultiSelect.vue'
import { downloadPdf, request } from '../api/http'
import { formatChallanNo } from '../utils/challanNo'

defineOptions({ name: 'Challans' })

const PAGE_SIZE = 30

const challans = ref([])
const companyIds = ref([])
const customerIds = ref([])
const billedFilter = ref('')
const search = ref('')
const error = ref('')
const loading = ref(false)
const savingBilledId = ref('')
const total = ref(0)
const hasMore = ref(true)
const sentinel = ref(null)
const booted = ref(false)

const hasActiveFilters = computed(() => Boolean(
  search.value.trim()
  || companyIds.value.length
  || customerIds.value.length
  || billedFilter.value,
))

let searchTimer = null
let observer = null
let clearingFilters = false

function formatDate(d) {
  if (!d) return '—'
  const dt = new Date(d)
  return `${String(dt.getDate()).padStart(2, '0')}/${String(dt.getMonth() + 1).padStart(2, '0')}/${dt.getFullYear()}`
}

async function loadCompanyOptions({ search: q }) {
  const data = await request('/api/company?active=1')
  const all = data.items || []
  const term = String(q || '').trim().toLowerCase()
  const items = term
    ? all.filter((c) => `${c.code} ${c.name}`.toLowerCase().includes(term))
    : all
  return { items, total: items.length, hasMore: false }
}

async function loadCustomerOptions({ search: q, skip, limit }) {
  return request(
    `/api/customers?search=${encodeURIComponent(q || '')}&limit=${limit}&skip=${skip}`,
  )
}

async function loadPage({ reset = false } = {}) {
  if (loading.value) return
  if (!reset && !hasMore.value) return

  loading.value = true
  error.value = ''
  try {
    const skip = reset ? 0 : challans.value.length
    const params = new URLSearchParams({
      search: search.value,
      limit: String(PAGE_SIZE),
      skip: String(skip),
    })
    if (companyIds.value.length) params.set('company', companyIds.value.join(','))
    if (customerIds.value.length) params.set('customer', customerIds.value.join(','))
    if (billedFilter.value) params.set('billed', billedFilter.value)
    const data = await request(`/api/challans?${params.toString()}`)
    const page = data.items || []
    total.value = data.total ?? page.length
    hasMore.value = Boolean(data.hasMore)
    challans.value = reset ? page : [...challans.value, ...page]
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

function onFiltersChanged() {
  if (clearingFilters) return
  hasMore.value = true
  loadPage({ reset: true })
}

function onSearchInput() {
  clearTimeout(searchTimer)
  searchTimer = setTimeout(onFiltersChanged, 250)
}

watch(companyIds, onFiltersChanged, { deep: true })
watch(customerIds, onFiltersChanged, { deep: true })

function onBilledFilterChange() {
  onFiltersChanged()
}

function clearFilters() {
  clearTimeout(searchTimer)
  clearingFilters = true
  search.value = ''
  companyIds.value = []
  customerIds.value = []
  billedFilter.value = ''
  clearingFilters = false
  onFiltersChanged()
}

async function download(c) {
  try {
    await downloadPdf(
      `/api/challans/${c._id}/pdf`,
      `delivery-challan-${formatChallanNo(c.company?.code, c.challanNo).replaceAll('/', '-')}.pdf`,
    )
  } catch (e) {
    error.value = e.message
  }
}

async function toggleBilled(c, event) {
  const billed = Boolean(event?.target?.checked)
  const prev = Boolean(c.billed)
  c.billed = billed
  savingBilledId.value = c._id
  error.value = ''
  try {
    await request(`/api/challans/${c._id}/billed`, {
      method: 'PATCH',
      body: JSON.stringify({ billed }),
    })
  } catch (e) {
    c.billed = prev
    if (event?.target) event.target.checked = prev
    error.value = e.message
  } finally {
    savingBilledId.value = ''
  }
}

async function remove(id) {
  if (!confirm('Delete this challan?')) return
  await request(`/api/challans/${id}`, { method: 'DELETE' })
  hasMore.value = true
  await loadPage({ reset: true })
}

function setupObserver() {
  observer?.disconnect()
  observer = new IntersectionObserver(
    (entries) => {
      if (entries.some((e) => e.isIntersecting)) loadPage()
    },
    { root: null, rootMargin: '200px', threshold: 0 },
  )
  if (sentinel.value) observer.observe(sentinel.value)
}

onMounted(async () => {
  await loadPage({ reset: true })
  await nextTick()
  setupObserver()
  booted.value = true
})

onActivated(async () => {
  if (!booted.value) return
  hasMore.value = true
  await loadPage({ reset: true })
  await nextTick()
  setupObserver()
})

onBeforeUnmount(() => {
  clearTimeout(searchTimer)
  observer?.disconnect()
})
</script>
