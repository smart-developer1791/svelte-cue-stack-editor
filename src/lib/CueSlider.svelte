<script lang="ts">
  let {
    label,
    hint,
    min = 0,
    max = 100,
    step = 1,
    accent = '#8df6ff',
    value = $bindable(),
  }: {
    label: string
    hint: string
    min?: number
    max?: number
    step?: number
    accent?: string
    value: number
  } = $props()

  const fill = $derived(Math.round(((value - min) / (max - min)) * 100))
</script>

<label
  class="grid gap-3 rounded-[20px] border border-white/10 bg-white/[0.03] p-[0.95rem]"
  style={`--accent:${accent}; --fill:${fill}%;`}
>
  <div class="flex items-start justify-between gap-4 max-[420px]:grid">
    <div class="min-w-0">
      <span class="block break-words text-sm font-semibold text-white">{label}</span>
      <small class="mt-1 block leading-6 text-cue-muted">{hint}</small>
    </div>
    <strong class="shrink-0 font-mono text-sm text-[var(--accent)]">{value}</strong>
  </div>

  <input class="cue-range w-full" type="range" bind:value={value} min={min} max={max} step={step} />
</label>
