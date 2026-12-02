<template>
  <div ref="root" class="relative">
    <button
      v-bind="attrs"
      ref="trigger"
      type="button"
      class="input flex w-full items-center justify-between gap-2 text-left !pr-3"
      :class="{ 'opacity-60 cursor-not-allowed': disabled }"
      :disabled="disabled"
      role="combobox"
      :aria-expanded="open"
      aria-haspopup="listbox"
      :aria-controls="panelId"
      :aria-activedescendant="open && activeIndex >= 0 ? optionId(activeIndex) : undefined"
      @click="toggle"
      @keydown="onTriggerKeydown"
    >
      <span class="truncate" :class="selectedOption ? 'text-ink' : 'text-muted/70'">
        {{ selectedOption?.label ?? placeholder }}
      </span>
      <ChevronDown
        class="w-4 h-4 shrink-0 text-muted transition-transform duration-150"
        :class="{ 'rotate-180': open }"
      />
    </button>

    <Teleport to="body">
      <div
        v-if="open"
        ref="panel"
        :id="panelId"
        class="fixed z-[220] overflow-hidden rounded-xl border border-line bg-white p-1.5 shadow-pop"
        :style="panelStyle"
        role="listbox"
        @mousedown.prevent
      >
        <div v-if="showSearch" class="px-0.5 pb-1.5">
          <div class="relative">
            <Search class="absolute left-3 top-1/2 h-3.5 w-3.5 -translate-y-1/2 text-muted" />
            <input
              ref="searchInput"
              v-model.trim="query"
              type="text"
              class="input !py-2 !pl-9 text-[12px]"
              placeholder="Search…"
              @keydown="onSearchKeydown"
            />
          </div>
        </div>
        <div class="max-h-[280px] overflow-y-auto overscroll-contain">
          <button
            v-for="(option, index) in filteredOptions"
            :id="optionId(index)"
            :key="`${String(option.value)}-${index}`"
            type="button"
            role="option"
            :aria-selected="isSelected(option.value)"
            class="flex w-full items-center gap-2 rounded-lg px-3 py-2 text-left text-[12.5px] transition-colors"
            :class="[
              option.disabled ? 'cursor-not-allowed opacity-40' : 'cursor-pointer',
              index === activeIndex ? 'bg-paper' : 'hover:bg-paper',
              isSelected(option.value) ? 'font-semibold text-ink' : 'text-ink/85',
            ]"
            :disabled="option.disabled"
            @mouseenter="activeIndex = index"
            @click="choose(option)"
          >
            <span class="min-w-0 flex-1 truncate">{{ option.label }}</span>
            <Check v-if="isSelected(option.value)" class="h-3.5 w-3.5 shrink-0 text-forest" />
          </button>
          <p v-if="!filteredOptions.length" class="px-3 py-2.5 text-[12px] text-muted">
            No matches
          </p>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { Fragment } from 'vue';
import { Check, ChevronDown, Search } from 'lucide-vue-next';

defineOptions({ inheritAttrs: false });

type Option = { label: string; value: any; disabled?: boolean };

const props = withDefaults(
  defineProps<{
    modelValue?: any;
    placeholder?: string;
    disabled?: boolean;
    searchable?: boolean;
  }>(),
  { placeholder: 'Select option', disabled: false, searchable: undefined },
);
const emit = defineEmits<{ 'update:modelValue': [any]; change: [any] }>();
const attrs = useAttrs();
const slots = useSlots();

const root = ref<HTMLElement | null>(null);
const trigger = ref<HTMLButtonElement | null>(null);
const panel = ref<HTMLElement | null>(null);
const searchInput = ref<HTMLInputElement | null>(null);
const open = ref(false);
const query = ref('');
const activeIndex = ref(-1);
const panelStyle = ref<Record<string, string>>({});
const panelId = `ui-select-${Math.random().toString(36).slice(2)}`;

function textOf(nodes: any): string {
  if (nodes === null || nodes === undefined) return '';
  if (typeof nodes === 'string' || typeof nodes === 'number') return String(nodes);
  if (Array.isArray(nodes)) return nodes.map(textOf).join('');
  if (typeof nodes === 'object' && nodes.children) return textOf(nodes.children);
  return '';
}

const options = computed<Option[]>(() => {
  const out: Option[] = [];
  const walk = (nodes: any) => {
    (Array.isArray(nodes) ? nodes : [nodes]).forEach((node: any) => {
      if (!node) return;
      if (Array.isArray(node)) return walk(node);
      if (node.type === Fragment) return walk(node.children);
      if (node.type === 'optgroup') return walk(node.children);
      if (node.type !== 'option') return;
      const label = textOf(node.children).trim();
      const value = node.props && 'value' in node.props ? node.props.value : label;
      out.push({
        label,
        value,
        disabled: node.props?.disabled !== undefined && node.props?.disabled !== false,
      });
    });
  };
  walk(slots.default?.() || []);
  return out;
});

const showSearch = computed(() => props.searchable ?? options.value.length > 8);
const selectedOption = computed(
  () =>
    options.value.find((option) => Object.is(option.value, props.modelValue)) ||
    options.value.find((option) => String(option.value) === String(props.modelValue)),
);
const filteredOptions = computed(() => {
  const q = query.value.toLowerCase();
  if (!q) return options.value;
  return options.value.filter((option) => option.label.toLowerCase().includes(q));
});

function optionId(index: number) {
  return `${panelId}-option-${index}`;
}
function isSelected(value: any) {
  return Object.is(value, props.modelValue) || String(value) === String(props.modelValue);
}

function position() {
  if (!trigger.value) return;
  const rect = trigger.value.getBoundingClientRect();
  const width = Math.max(rect.width, 190);
  const maxLeft = Math.max(8, window.innerWidth - width - 8);
  const below = window.innerHeight - rect.bottom;
  const openUp = below < 300 && rect.top > below;
  panelStyle.value = {
    left: `${Math.min(Math.max(8, rect.left), maxLeft)}px`,
    width: `${width}px`,
    top: openUp ? `${rect.top - 6}px` : `${rect.bottom + 6}px`,
    transform: openUp ? 'translateY(-100%)' : 'translateY(0)',
  };
}

async function toggle() {
  if (props.disabled) return;
  if (open.value) return close();
  open.value = true;
  query.value = '';
  activeIndex.value = Math.max(
    0,
    options.value.findIndex((option) => isSelected(option.value)),
  );
  await nextTick();
  position();
  if (showSearch.value) searchInput.value?.focus();
}

function close() {
  open.value = false;
  query.value = '';
}

function choose(option: Option) {
  if (option.disabled) return;
  emit('update:modelValue', option.value);
  emit('change', option.value);
  close();
  trigger.value?.focus();
}

function onTriggerKeydown(event: KeyboardEvent) {
  if (props.disabled) return;
  if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
    event.preventDefault();
    if (!open.value) return toggle();
    activeIndex.value = Math.min(
      options.value.length - 1,
      Math.max(0, activeIndex.value + (event.key === 'ArrowDown' ? 1 : -1)),
    );
  } else if (event.key === 'Enter' || event.key === ' ') {
    if (!open.value) return;
    event.preventDefault();
    const option = options.value[activeIndex.value];
    if (option) choose(option);
  } else if (event.key === 'Escape') {
    close();
  } else if (event.key === 'Home' && open.value) {
    event.preventDefault();
    activeIndex.value = 0;
  } else if (event.key === 'End' && open.value) {
    event.preventDefault();
    activeIndex.value = options.value.length - 1;
  }
}

function onSearchKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') close();
  if (event.key === 'ArrowDown') {
    event.preventDefault();
    activeIndex.value = Math.min(filteredOptions.value.length - 1, activeIndex.value + 1);
  }
  if (event.key === 'ArrowUp') {
    event.preventDefault();
    activeIndex.value = Math.max(0, activeIndex.value - 1);
  }
  if (event.key === 'Enter') {
    event.preventDefault();
    const option = filteredOptions.value[activeIndex.value];
    if (option) choose(option);
  }
}

function onDocumentClick(event: MouseEvent) {
  const target = event.target as Node;
  if (!root.value?.contains(target) && !panel.value?.contains(target)) close();
}
function onViewportChange() {
  if (open.value) position();
}

onMounted(() => {
  document.addEventListener('mousedown', onDocumentClick);
  window.addEventListener('resize', onViewportChange);
  window.addEventListener('scroll', onViewportChange, true);
});
onBeforeUnmount(() => {
  document.removeEventListener('mousedown', onDocumentClick);
  window.removeEventListener('resize', onViewportChange);
  window.removeEventListener('scroll', onViewportChange, true);
});
</script>
