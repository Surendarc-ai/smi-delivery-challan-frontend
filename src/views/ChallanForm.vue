<template>
  <div class="card">
    <div
      v-if="toast"
      class="fixed top-4 right-4 z-[100] max-w-sm px-4 py-3 rounded-lg bg-emerald-600 text-white text-sm font-medium shadow-lg"
      role="status"
    >
      {{ toast }}
    </div>
    <h1>{{ isEdit ? `Edit Challan ${challanNoDisplay}` : 'New Delivery Challan' }}</h1>
    <p v-if="error" class="error">{{ error }}</p>

    <div class="grid-2">
      <div class="field">
        <label class="label">Company *</label>
        <select
          v-model="form.company"
          class="select w-full min-w-0"
          :disabled="isEdit"
          @change="onCompanyChange"
        >
          <option value="" disabled>Select company</option>
          <option v-for="c in companies" :key="c.id || c._id" :value="c.id || c._id">
            {{ c.code }} — {{ c.name }}
          </option>
        </select>
      </div>
      <div class="field">
        <label class="label">Challan No.</label>
        <input
          class="input w-full min-w-0 bg-slate-50 text-slate-700"
          :value="challanNoDisplay"
          readonly
          tabindex="-1"
        />
        <p v-if="!isEdit" class="empty mt-1 text-xs">
          Auto number for selected company (next on save)
        </p>
      </div>
      <div class="field">
        <label class="label">Date *</label>
        <input v-model="form.date" type="date" class="input w-full min-w-0" />
      </div>
      <div class="field">
        <label class="label">Customer (M/s) *</label>
        <SearchableSelect
          v-model="form.customer"
          placeholder="Select customer"
          search-placeholder="Type to search customers..."
          :load-options="loadCustomers"
          option-label="name"
          :initial-option="selectedCustomer"
          @select="onCustomerSelect"
        />
      </div>
      <div class="field">
        <label class="label">Party's D.C. No.</label>
        <input v-model="form.partyDcNo" class="input w-full min-w-0" />
      </div>
      <div class="field">
        <label class="label">Party D.C. Date</label>
        <input v-model="form.partyDcDate" type="date" class="input w-full min-w-0" />
      </div>
      <div class="field">
        <label class="label">Party GSTIN</label>
        <input v-model="form.partyGstin" class="input w-full min-w-0" />
      </div>
    </div>

    <h2 class="text-[15px] font-semibold mt-[18px] mb-2.5 text-slate-800">Line items</h2>
    <div class="line-row line-row-head hidden md:grid">
      <span class="label mb-0">Item</span>
      <span class="label mb-0">Description</span>
      <span class="label mb-0">Qty</span>
      <span class="label mb-0">Rate</span>
      <span class="label mb-0">Amount</span>
      <span></span>
    </div>
    <div v-for="(line, idx) in form.lines" :key="idx" class="line-row">
      <SearchableSelect
        v-model="line.itemId"
        placeholder="Select item"
        search-placeholder="Search items..."
        :load-options="loadItems"
        :option-label="itemOptionLabel"
        :initial-option="line.itemOption"
        @select="(item) => onItemSelect(line, item)"
      />
      <input
        v-model="line.description"
        class="input"
        placeholder="Description (editable)"
      />
      <input
        v-model="line.quantity"
        type="number"
        min="0"
        step="1"
        class="input"
        placeholder="Qty"
        @input="recalcLineAmount(line)"
      />
      <input
        v-model="line.rate"
        type="number"
        min="0"
        step="0.01"
        class="input"
        placeholder="Rate"
        @input="recalcLineAmount(line)"
      />
      <input
        class="input bg-slate-50"
        :value="lineAmountDisplay(line)"
        readonly
        tabindex="-1"
        placeholder="Amount"
      />
      <button class="btn danger" type="button" @click="form.lines.splice(idx, 1)">×</button>
    </div>
    <div class="flex justify-between items-center gap-3 mt-1 mb-2">
      <button class="btn secondary" type="button" @click="addLine">+ Add line</button>
      <p class="m-0 text-sm font-semibold text-slate-700">Total: {{ totalAmountDisplay }}</p>
    </div>

    <div class="field mt-5">
      <label class="label">Approx value</label>
      <input
        v-model="form.approxValue"
        class="input w-full min-w-0"
        type="text"
        placeholder="Approx value"
      />
    </div>

    <div class="field mt-5">
      <label class="label">Summary</label>
      <textarea
        v-model="form.notes"
        class="input w-full min-w-0 min-h-[100px]"
        placeholder="Add summary or notes for this challan..."
      />
    </div>

    <div class="actions mt-5">
      <button class="btn" type="button" :disabled="saving" @click="save">{{ saving ? 'Saving...' : 'Save' }}</button>
      <button v-if="isEdit" class="btn secondary" type="button" @click="download">View PDF</button>
      <router-link class="btn secondary" to="/challans">Cancel</router-link>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import SearchableSelect from '../components/SearchableSelect.vue'
import { downloadPdf, request } from '../api/http'
import { formatChallanNo } from '../utils/challanNo'

const route = useRoute()
const router = useRouter()
const isEdit = computed(() => !!route.params.id)
const selectedCustomer = ref(null)
const companies = ref([])
const nextChallanNo = ref(null)
const error = ref('')
const saving = ref(false)
const toast = ref('')
let toastTimer = null

function showToast(message) {
  toast.value = message
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toast.value = ''
  }, 2500)
}

const form = reactive({
  company: '',
  challanNo: '',
  customer: '',
  date: new Date().toISOString().slice(0, 10),
  partyDcNo: '',
  partyDcDate: '',
  partyGstin: '',
  approxValue: '',
  notes: '',
  lines: [emptyLine()],
})

const selectedCompanyCode = computed(() => {
  const c = companies.value.find((x) => String(x.id || x._id) === String(form.company))
  return c?.code || ''
})

const challanNoDisplay = computed(() => {
  const no = isEdit.value && form.challanNo !== ''
    ? form.challanNo
    : nextChallanNo.value
  if (!selectedCompanyCode.value && (no == null || no === '')) return 'Auto'
  return formatChallanNo(selectedCompanyCode.value, no)
})

function emptyLine() {
  return {
    itemId: '',
    itemName: '',
    itemOption: null,
    description: '',
    hsnCode: '',
    quantity: '',
    rate: '',
    amount: 0,
    unit: 'Nos',
  }
}

function lineAmount(line) {
  const qty = Number(line?.quantity) || 0
  const rate = Number(line?.rate) || 0
  return Math.round(qty * rate * 100) / 100
}

function lineAmountDisplay(line) {
  const n = lineAmount(line)
  return Number.isInteger(n) ? String(n) : n.toFixed(2)
}

function recalcLineAmount(line) {
  line.amount = lineAmount(line)
}

const totalAmountDisplay = computed(() => {
  const total = form.lines.reduce((sum, line) => sum + lineAmount(line), 0)
  return Number.isInteger(total) ? String(total) : total.toFixed(2)
})

function addLine() {
  form.lines.push(emptyLine())
}

async function loadCustomers({ search, skip, limit }) {
  return request(
    `/api/customers?search=${encodeURIComponent(search || '')}&limit=${limit}&skip=${skip}`,
  )
}

async function loadItems({ search, skip, limit }) {
  return request(
    `/api/items?search=${encodeURIComponent(search || '')}&limit=${limit}&skip=${skip}`,
  )
}

function onCustomerSelect(customer) {
  selectedCustomer.value = customer
  if (customer?.gstin && !form.partyGstin) {
    form.partyGstin = customer.gstin
  }
}

function itemOptionLabel(item) {
  if (!item) return ''
  return item.hsnCode ? `${item.description} (HSN ${item.hsnCode})` : item.description
}

function onItemSelect(line, item) {
  if (!item) return
  line.itemId = item._id || ''
  line.itemName = item.description || ''
  line.itemOption = item
  line.hsnCode = item.hsnCode || ''
  line.rate = item.rate != null && item.rate !== '' ? item.rate : ''
  if (!line.unit?.trim() || line.unit === 'Nos') {
    line.unit = item.unit || 'Nos'
  }
  recalcLineAmount(line)
}

async function loadCompanies() {
  const data = await request('/api/company?active=1')
  companies.value = data.items || []
  if (!isEdit.value && !form.company && companies.value.length) {
    form.company = companies.value[0].id || companies.value[0]._id
  }
}

async function onCompanyChange() {
  nextChallanNo.value = null
  await loadNextNumber()
}

async function loadChallan() {
  if (!isEdit.value) return
  const c = await request(`/api/challans/${route.params.id}`)
  form.challanNo = c.challanNo
  form.company = c.company?._id || c.company?.id || c.company || ''
  if (c.company && typeof c.company === 'object' && !companies.value.find((x) => String(x.id || x._id) === String(form.company))) {
    companies.value = [...companies.value, {
      id: c.company._id,
      _id: c.company._id,
      code: c.company.code,
      name: c.company.name,
    }]
  }
  form.customer = c.customer?._id || c.customer || ''
  selectedCustomer.value = c.customer && typeof c.customer === 'object' ? c.customer : null
  form.date = c.date ? new Date(c.date).toISOString().slice(0, 10) : ''
  form.partyDcNo = c.partyDcNo || ''
  form.partyDcDate = c.partyDcDate ? new Date(c.partyDcDate).toISOString().slice(0, 10) : ''
  form.partyGstin = c.partyGstin || ''
  form.approxValue = c.approxValue || ''
  form.notes = c.notes || ''
  form.lines = (c.lines || []).map((l) => {
    const item = l.item && typeof l.item === 'object' ? l.item : null
    const itemId = String(item?._id || l.item || '')
    const itemName = item?.description || l.itemName || ''
    const rate = l.rate != null ? l.rate : (item?.rate ?? '')
    const quantity = l.quantity
    const amount = l.amount != null
      ? l.amount
      : Math.round((Number(quantity) || 0) * (Number(rate) || 0) * 100) / 100
    return {
      itemId,
      itemName,
      itemOption: item || (itemId && itemName
        ? {
          _id: itemId,
          description: itemName,
          unit: l.unit,
          hsnCode: l.hsnCode || item?.hsnCode || '',
          rate,
        }
        : null),
      description: l.description || '',
      hsnCode: l.hsnCode || item?.hsnCode || '',
      quantity,
      rate,
      amount,
      unit: l.unit || 'Nos',
    }
  })
  if (!form.lines.length) addLine()
}

async function save() {
  saving.value = true
  error.value = ''
  try {
    const payload = {
      company: form.company,
      customer: form.customer,
      date: form.date,
      partyDcNo: form.partyDcNo,
      partyDcDate: form.partyDcDate || null,
      partyGstin: form.partyGstin,
      approxValue: form.approxValue,
      notes: form.notes,
      lines: form.lines
        .filter((l) => l.itemId || l.description?.trim() || l.itemName?.trim())
        .map((l) => {
          const quantity = Number(l.quantity) || 0
          const rate = Number(l.rate) || 0
          return {
            itemId: l.itemId || null,
            itemName: l.itemName || l.itemOption?.description || '',
            description: (l.description || l.itemName || l.itemOption?.description || '').trim(),
            hsnCode: l.hsnCode || l.itemOption?.hsnCode || '',
            quantity,
            rate,
            amount: Math.round(quantity * rate * 100) / 100,
            unit: l.unit || 'Nos',
          }
        }),
    }
    if (!payload.company) throw new Error('Company is required')
    if (!payload.customer || !payload.date) throw new Error('Customer and date are required')
    if (!payload.lines.length) throw new Error('Add at least one line item')
    if (payload.lines.some((l) => !l.itemId)) {
      throw new Error('Select an item for each line')
    }

    if (isEdit.value) {
      await request(`/api/challans/${route.params.id}`, {
        method: 'PUT',
        body: JSON.stringify(payload),
      })
      showToast('Edited successfully')
    } else {
      const created = await request('/api/challans', {
        method: 'POST',
        body: JSON.stringify(payload),
      })
      await router.replace({ name: 'ChallanEdit', params: { id: created._id } })
      await loadChallan()
      showToast('Created successfully')
    }
  } catch (e) {
    error.value = e.message
  } finally {
    saving.value = false
  }
}

async function download() {
  try {
    await downloadPdf(
      `/api/challans/${route.params.id}/pdf`,
      `delivery-challan-${String(challanNoDisplay.value).replaceAll('/', '-') || 'draft'}.pdf`,
    )
  } catch (e) {
    error.value = e.message
  }
}

async function loadNextNumber() {
  if (isEdit.value) return
  if (!form.company) {
    nextChallanNo.value = null
    return
  }
  const data = await request(`/api/challans/next-number?company=${encodeURIComponent(form.company)}`)
  nextChallanNo.value = data.challanNo
}

onMounted(async () => {
  try {
    await loadCompanies()
    await Promise.all([loadNextNumber(), loadChallan()])
  } catch (e) {
    error.value = e.message
  }
})

onBeforeUnmount(() => {
  clearTimeout(toastTimer)
})
</script>
