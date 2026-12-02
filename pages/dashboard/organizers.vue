<template>
  <div class="space-y-4">
    <section class="surface p-4 flex flex-col sm:flex-row gap-2">
      <div class="relative flex-1">
        <Search class="w-4 h-4 text-muted absolute left-3.5 top-1/2 -translate-y-1/2" />
        <input v-model="search" type="search" placeholder="Search organizers by name, email or slug" class="input !pl-10 !py-2.5" />
      </div>
      <button class="btn-secondary btn-sm shrink-0" type="button" @click="load">
        <RefreshCcw class="w-3.5 h-3.5" :class="{ 'animate-spin': loading }" /> Refresh
      </button>
    </section>

    <div v-if="error" class="surface p-4 border-coral/30 bg-coral/5 flex items-start gap-3">
      <AlertTriangle class="w-5 h-5 text-coral shrink-0 mt-0.5" />
      <p class="text-sm text-ink flex-1">{{ error }}</p>
      <button class="btn-secondary btn-sm" type="button" @click="load">Retry</button>
    </div>

    <section class="table-wrap">
      <div v-if="loading" class="p-5 space-y-2.5">
        <div v-for="n in 6" :key="n" class="skeleton h-12" />
      </div>
      <UiEmpty v-else-if="!filtered.length" title="No organizers match" message="Try a different search." class="!py-14">
        <template #icon><Building2 class="w-6 h-6" /></template>
      </UiEmpty>
      <table v-else class="table min-w-[860px]">
        <thead>
          <tr>
            <th>Organizer</th>
            <th>Contact email</th>
            <th>Tenant slug</th>
            <th>Payments</th>
            <th>Status</th>
            <th class="text-right">Action</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="tenant in filtered" :key="tenant._id">
            <td class="max-w-[240px]">
              <p class="text-[13px] font-semibold text-ink truncate">{{ tenant.name }}</p>
              <p class="mono text-[9.5px] text-muted truncate">{{ tenant._id }}</p>
            </td>
            <td class="max-w-[220px]">
              <p class="text-[12px] text-ink truncate">{{ tenant.contactEmail || '—' }}</p>
            </td>
            <td>
              <p class="mono text-[11px] text-ink">{{ tenant.slug }}</p>
              <p class="text-[10px] text-muted">{{ tenant.slug }}.ticketr.org</p>
            </td>
            <td>
              <p class="text-[11.5px] font-medium text-ink">
                {{ tenant.paymentMethod === 'MANUAL_TRANSFER' ? 'Bank transfer' : 'Paystack' }}
              </p>
              <p v-if="tenant.primaryRemittanceAccount?.bankName" class="text-[9.5px] text-muted">
                {{ tenant.primaryRemittanceAccount.bankName }}
              </p>
            </td>
            <td><UiBadge :value="tenant.status" dot /></td>
            <td>
              <div class="flex justify-end">
                <button class="btn-secondary btn-sm" type="button" @click="openEdit(tenant)">
                  Edit tenant
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <UiModal :open="!!editTarget" title="Edit organizer tenant" eyebrow="Platform admin" @close="editTarget = null">
      <div v-if="editTarget" class="space-y-3.5">
        <div>
          <label class="label">Organizer name</label>
          <input v-model.trim="form.name" type="text" class="input" />
        </div>
        <div>
          <label class="label">Contact email</label>
          <input v-model.trim="form.contactEmail" type="email" class="input" />
        </div>
        <div>
          <label class="label">Tenant slug <span class="text-coral">*</span></label>
          <input v-model.trim="form.slug" type="text" class="input mono" placeholder="rebellion" />
          <p class="text-[10.5px] text-muted mt-1.5">
            Public URL: <span class="mono text-ink">{{ form.slug || '…' }}.ticketr.org</span>
          </p>
        </div>
        <div class="rounded-xl bg-amber-50 border border-amber-200 p-3 text-[11px] text-amber-900 leading-relaxed">
          Changing the slug changes the tenant’s subdomain and every <span class="mono">?tenant=</span> link.
          Events and orders stay attached because they use the internal tenant ID. Existing shared links will stop working.
        </div>
        <div>
          <label class="label">Payment method</label>
          <UiSelect v-model="form.paymentMethod" class="input">
            <option value="PAYSTACK">Paystack — card / instant payment</option>
            <option value="MANUAL_TRANSFER">Bank transfer — organizer reviews receipt</option>
          </UiSelect>
          <p class="text-[10.5px] text-muted mt-1.5 leading-relaxed">
            This applies to every event under this tenant. For bank transfer, the organizer must add a
            remittance account in their own Settings; buyers then see the bank name and account number.
          </p>
        </div>
        <div>
          <label class="label">Status</label>
          <UiSelect v-model="form.status" class="input">
            <option value="ACTIVE">Active</option>
            <option value="PENDING">Pending</option>
            <option value="SUSPENDED">Suspended</option>
          </UiSelect>
        </div>
        <p v-if="formError" class="field-error">{{ formError }}</p>
      </div>
      <template #footer>
        <button class="btn-primary" type="button" :disabled="saving" @click="save">
          {{ saving ? 'Saving…' : 'Save tenant' }}
        </button>
        <button class="btn-secondary" type="button" @click="editTarget = null">Cancel</button>
      </template>
    </UiModal>
  </div>
</template>

<script setup lang="ts">
import { AlertTriangle, Building2, RefreshCcw, Search } from 'lucide-vue-next';
import { toast } from 'vue-sonner';

definePageMeta({ layout: 'superadmin' });

const tenants = ref<any[]>([]);
const loading = ref(true);
const error = ref('');
const search = ref('');
const editTarget = ref<any>(null);
const saving = ref(false);
const formError = ref('');
const form = reactive({ name: '', contactEmail: '', slug: '', status: 'ACTIVE', paymentMethod: 'PAYSTACK' });

const filtered = computed(() => {
  const query = search.value.trim().toLowerCase();
  if (!query) return tenants.value;
  return tenants.value.filter((tenant) =>
    [tenant.name, tenant.contactEmail, tenant.slug]
      .filter(Boolean)
      .some((value) => String(value).toLowerCase().includes(query)),
  );
});

async function load() {
  loading.value = true;
  error.value = '';
  try {
    tenants.value = await apiRequest<any[]>('/tenants');
  } catch (err) {
    error.value = errorMessage(err);
    tenants.value = [];
  } finally {
    loading.value = false;
  }
}

function openEdit(tenant: any) {
  editTarget.value = tenant;
  form.name = tenant.name || '';
  form.contactEmail = tenant.contactEmail || '';
  form.slug = tenant.slug || '';
  form.status = tenant.status || 'ACTIVE';
  form.paymentMethod = tenant.paymentMethod || 'PAYSTACK';
  formError.value = '';
}

async function save() {
  formError.value = '';
  const slug = form.slug.toLowerCase().trim();
  if (!/^[a-z0-9](?:[a-z0-9-]{1,61}[a-z0-9])?$/.test(slug)) {
    formError.value = 'Slug must contain only lowercase letters, numbers and hyphens.';
    return;
  }
  saving.value = true;
  try {
    await apiRequest(`/tenants/${editTarget.value._id}`, {
      method: 'PATCH',
      body: {
        name: form.name,
        contactEmail: form.contactEmail,
        slug,
        status: form.status,
        paymentMethod: form.paymentMethod,
      },
    });
    toast.success('Organizer tenant updated');
    editTarget.value = null;
    await load();
  } catch (err) {
    formError.value = errorMessage(err);
  } finally {
    saving.value = false;
  }
}

onMounted(load);
useSeoMeta({ title: 'Organizers', robots: 'noindex, nofollow' });
</script>
