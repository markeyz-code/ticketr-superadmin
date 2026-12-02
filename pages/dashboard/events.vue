<template>
  <div class="space-y-4">
    <section class="surface p-4 flex flex-col sm:flex-row gap-2">
      <div class="relative flex-1">
        <Search class="w-4 h-4 text-muted absolute left-3.5 top-1/2 -translate-y-1/2" />
        <input v-model="search" type="search" placeholder="Search events or organizers" class="input !pl-10 !py-2.5" />
      </div>
      <UiSelect v-model="status" class="input sm:w-40 !py-2.5">
        <option value="ALL">All statuses</option>
        <option value="PUBLISHED">Published</option>
        <option value="DRAFT">Draft</option>
        <option value="COMPLETED">Completed</option>
        <option value="CANCELLED">Cancelled</option>
      </UiSelect>
      <button class="btn-secondary btn-sm shrink-0" type="button" @click="load">Refresh</button>
    </section>

    <div v-if="error" class="surface p-4 border-coral/30 bg-coral/5 flex items-start gap-3">
      <AlertTriangle class="w-5 h-5 text-coral shrink-0 mt-0.5" />
      <p class="text-sm text-ink flex-1">{{ error }}</p>
      <button class="btn-secondary btn-sm" type="button" @click="load">Retry</button>
    </div>

    <section class="table-wrap">
      <div v-if="loading" class="p-5 space-y-2.5">
        <div v-for="n in 7" :key="n" class="skeleton h-12" />
      </div>
      <UiEmpty v-else-if="!filtered.length" title="No events match" message="Try a different search or status." class="!py-14">
        <template #icon><Ticket class="w-6 h-6" /></template>
      </UiEmpty>
      <table v-else class="table min-w-[820px]">
        <thead>
          <tr>
            <th>Event</th>
            <th>Organizer</th>
            <th>Date</th>
            <th>Capacity</th>
            <th>Status</th>
            <th class="text-right">Links</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="event in filtered" :key="event._id">
            <td class="max-w-[280px]">
              <p class="text-[13px] font-semibold text-ink truncate">{{ event.title }}</p>
              <p class="text-[11px] text-muted truncate">{{ event.location }}</p>
            </td>
            <td class="max-w-[220px]">
              <p class="text-[12px] text-ink truncate">{{ event.tenantId?.name || '—' }}</p>
              <p v-if="event.tenantId?.contactEmail" class="text-[10.5px] text-forest truncate" :title="event.tenantId.contactEmail">
                {{ event.tenantId.contactEmail }}
              </p>
              <p v-else class="text-[10.5px] text-muted truncate">No contact email</p>
              <p class="mono text-[9px] text-muted truncate" :title="`Tenant slug: ${event.tenantId?.slug || '—'}`">
                Tenant: {{ event.tenantId?.slug || '—' }}
              </p>
            </td>
            <td class="whitespace-nowrap text-[11.5px] text-ink">{{ formatDate(event.startDate, { day: 'numeric', month: 'short', year: 'numeric' }) }}</td>
            <td class="text-[12px] text-ink">{{ (event.capacity || 0).toLocaleString() }}</td>
            <td><UiBadge :value="event.status" dot /></td>
            <td>
              <div class="flex justify-end gap-1">
                <button
                  class="btn-ghost btn-sm"
                  type="button"
                  title="Set platform markup"
                  @click="openMarkup(event)"
                >
                  <Percent class="w-4 h-4" />
                </button>
                <a
                  v-if="event.tenantId?.slug"
                  :href="`${publicUrl}/event/${event.slug}?tenant=${event.tenantId.slug}`"
                  target="_blank"
                  class="btn-ghost btn-sm"
                  title="Open event page"
                >
                  <ExternalLink class="w-4 h-4" />
                </a>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <div v-if="lastPage > 1" class="flex items-center justify-between">
      <p class="text-[12px] text-muted">Page {{ page }} of {{ lastPage }} · {{ total }} events</p>
      <div class="flex gap-2">
        <button class="btn-secondary btn-sm" type="button" :disabled="page <= 1" @click="changePage(page - 1)">Previous</button>
        <button class="btn-secondary btn-sm" type="button" :disabled="page >= lastPage" @click="changePage(page + 1)">Next</button>
      </div>
    </div>

    <UiModal
      :open="markupOpen"
      title="Platform markup"
      :eyebrow="markupEvent?.title || 'Event'"
      description="Set the per-ticket platform markup for each tier. Changes apply to new orders; existing orders keep the price they were charged."
      size="xl"
      @close="markupOpen = false"
    >
      <div v-if="markupLoading" class="space-y-2">
        <div v-for="n in 3" :key="n" class="skeleton h-20" />
      </div>
      <p v-else-if="markupError" class="field-error">{{ markupError }}</p>
      <div v-else class="space-y-3">
        <div v-for="tier in markupTiers" :key="tier._id" class="rounded-xl border border-line p-3.5 space-y-3">
          <div class="flex items-start justify-between gap-3">
            <div>
              <p class="text-[13px] font-semibold text-ink">{{ tier.name }}</p>
              <p class="text-[11px] text-muted">Ticket price: {{ formatMoney(tier.price) }} · {{ tier.remaining }} left</p>
            </div>
            <span v-if="Number(tier.markupFee) > 0" class="chip-lime !text-[9px]">
              {{ tier.markupFeeType === 'PERCENTAGE' ? `${tier.markupFee}%` : formatMoney(tier.markupFee) }}
            </span>
            <span v-else class="text-[10px] text-muted">No markup</span>
          </div>
          <div class="grid sm:grid-cols-3 gap-2.5">
            <div>
              <label class="label">Markup ({{ tier.markupFeeType === 'PERCENTAGE' ? '%' : '₦' }})</label>
              <input v-model.number="tier.markupFee" type="number" min="0" step="0.5" class="input !py-2.5" />
            </div>
            <div>
              <label class="label">Type</label>
              <UiSelect v-model="tier.markupFeeType" class="input !py-2.5">
                <option value="FLAT">Flat per ticket</option>
                <option value="PERCENTAGE">Percent of price</option>
              </UiSelect>
            </div>
            <div>
              <label class="label">Who pays</label>
              <UiSelect v-model="tier.markupStrategy" class="input !py-2.5">
                <option value="ADD_TO_FEE">Buyer pays at checkout</option>
                <option value="DEDUCT_FROM_FEE">Deduct from organizer payout</option>
              </UiSelect>
            </div>
          </div>
          <div class="flex items-center justify-between gap-3">
            <p class="text-[10.5px] text-muted">
              Buyer pays adds a visible Platform fee. Deduct keeps the buyer price and reduces the organizer’s net.
            </p>
            <button class="btn-primary btn-sm shrink-0" type="button" :disabled="markupSaving === tier._id" @click="saveMarkup(tier)">
              {{ markupSaving === tier._id ? 'Saving…' : 'Save tier' }}
            </button>
          </div>
        </div>
        <UiEmpty v-if="!markupTiers.length" title="No ticket tiers" message="This event has no tiers to configure." />
      </div>
      <template #footer>
        <button class="btn-secondary" type="button" @click="markupOpen = false">Done</button>
      </template>
    </UiModal>
  </div>
</template>

<script setup lang="ts">
import { AlertTriangle, ExternalLink, Percent, Search, Ticket } from 'lucide-vue-next';
import { toast } from 'vue-sonner';

definePageMeta({ layout: 'superadmin' });

const config = useRuntimeConfig();
const publicUrl = computed(() => appOrigin('public'));

const events = ref<any[]>([]);
const loading = ref(true);
const error = ref('');
const search = ref('');
const status = ref('ALL');
const page = ref(1);
const limit = 50;
const lastPage = ref(1);
const total = ref(0);

const filtered = computed(() => {
  const query = search.value.trim().toLowerCase();
  return events.value.filter((event) => {
    const matchesStatus = status.value === 'ALL' || event.status === status.value;
    const matchesSearch =
      !query ||
      event.title?.toLowerCase().includes(query) ||
      event.location?.toLowerCase().includes(query) ||
      event.tenantId?.name?.toLowerCase().includes(query) ||
      event.tenantId?.contactEmail?.toLowerCase().includes(query) ||
      event.tenantId?.slug?.toLowerCase().includes(query);
    return matchesStatus && matchesSearch;
  });
});

async function load() {
  loading.value = true;
  error.value = '';
  try {
    const data = await apiRequest<any>(`/events/superadmin/all?page=${page.value}&limit=${limit}`);
    events.value = data?.data || (Array.isArray(data) ? data : []);
    lastPage.value = data?.metadata?.lastPage || 1;
    total.value = data?.metadata?.total || events.value.length;
  } catch (err) {
    error.value = errorMessage(err);
    events.value = [];
  } finally {
    loading.value = false;
  }
}

function changePage(next: number) {
  if (next < 1 || next > lastPage.value) return;
  page.value = next;
  load();
}

const markupOpen = ref(false);
const markupEvent = ref<any>(null);
const markupTiers = ref<any[]>([]);
const markupLoading = ref(false);
const markupError = ref('');
const markupSaving = ref('');

async function openMarkup(event: any) {
  markupEvent.value = event;
  markupOpen.value = true;
  markupLoading.value = true;
  markupError.value = '';
  markupTiers.value = [];
  try {
    const data = await apiRequest<any>(`/events/superadmin/${event._id}`);
    markupTiers.value = (data.tiers || []).map((tier: any) => ({
      ...tier,
      markupFee: Number(tier.markupFee) || 0,
      markupFeeType: tier.markupFeeType || 'FLAT',
      markupStrategy: tier.markupStrategy || 'ADD_TO_FEE',
    }));
  } catch (err) {
    markupError.value = errorMessage(err);
  } finally {
    markupLoading.value = false;
  }
}

async function saveMarkup(tier: any) {
  markupError.value = '';
  markupSaving.value = tier._id;
  try {
    const updated = await apiRequest<any>(`/events/superadmin/${markupEvent.value._id}/tiers/${tier._id}`, {
      method: 'PATCH',
      body: {
        markupFee: Number(tier.markupFee) || 0,
        markupFeeType: tier.markupFeeType,
        markupStrategy: tier.markupStrategy,
      },
    });
    Object.assign(tier, {
      ...updated,
      markupFee: Number(updated.markupFee) || 0,
      markupFeeType: updated.markupFeeType || tier.markupFeeType,
      markupStrategy: updated.markupStrategy || tier.markupStrategy,
    });
    toast.success(`Markup saved for ${tier.name}`);
  } catch (err) {
    markupError.value = errorMessage(err);
  } finally {
    markupSaving.value = '';
  }
}

onMounted(load);
useSeoMeta({ title: 'All events', robots: 'noindex, nofollow' });
</script>
