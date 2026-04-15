<svelte:head>
  <title>Cueframe</title>
  <meta
    name="description"
    content="Cueframe is a Svelte cue stack editor built to show animated list reordering, live bindings, and fast editing without heavy state glue."
  />
</svelte:head>

<script lang="ts">
  import { flip } from 'svelte/animate'
  import { fade, fly } from 'svelte/transition'
  import CueSlider from './lib/CueSlider.svelte'

  type SortMode = 'manual' | 'intensity' | 'focus' | 'duration'
  type StageMode = 'standby' | 'rehearsal' | 'live'

  interface Cue {
    id: string
    label: string
    group: string
    notes: string
    color: string
    duration: number
    intensity: number
    focus: number
    armed: boolean
  }

  const sortModes: Array<{ id: SortMode; label: string; note: string }> = [
    { id: 'manual', label: 'Manual', note: 'Move cards directly in the running order.' },
    { id: 'intensity', label: 'Intensity', note: 'Hotter cues rise to the top.' },
    { id: 'focus', label: 'Focus', note: 'Cleaner, tighter cues lead the stack.' },
    { id: 'duration', label: 'Duration', note: 'Longer holds move up first.' },
  ]

  const stageModes: Array<{ id: StageMode; label: string }> = [
    { id: 'standby', label: 'Standby' },
    { id: 'rehearsal', label: 'Rehearsal' },
    { id: 'live', label: 'Live' },
  ]

  const initialCues: Cue[] = [
    {
      id: 'cue-1',
      label: 'House hush',
      group: 'Atmosphere',
      notes: 'Pull aisle spill down and tighten the room tone.',
      color: '#8df6ff',
      duration: 42,
      intensity: 46,
      focus: 82,
      armed: true,
    },
    {
      id: 'cue-2',
      label: 'Title wash',
      group: 'Open',
      notes: 'Warm front wash with a slow reveal on the title plane.',
      color: '#ffc76b',
      duration: 28,
      intensity: 84,
      focus: 68,
      armed: true,
    },
    {
      id: 'cue-3',
      label: 'Guest lane',
      group: 'Interview',
      notes: 'Brighten the center lane and keep edge spill under control.',
      color: '#8bffcb',
      duration: 36,
      intensity: 66,
      focus: 88,
      armed: true,
    },
    {
      id: 'cue-4',
      label: 'Panel reset',
      group: 'Transition',
      notes: 'Cool the stage down and restore the grid before the next handoff.',
      color: '#7ea6ff',
      duration: 18,
      intensity: 38,
      focus: 74,
      armed: false,
    },
    {
      id: 'cue-5',
      label: 'Applause bed',
      group: 'Audience',
      notes: 'Lift the perimeter with a softer crowd-facing pass.',
      color: '#ff9c87',
      duration: 24,
      intensity: 58,
      focus: 54,
      armed: true,
    },
  ]

  const clamp = (value: number, min = 0, max = 100) => Math.min(max, Math.max(min, value))

  let cues = $state<Cue[]>(initialCues.map((cue) => ({ ...cue })))
  let sortMode = $state<SortMode>('manual')
  let stageMode = $state<StageMode>('live')
  let showOnlyArmed = $state(false)
  let cueCounter = $state(initialCues.length + 1)
  let masterLift = $state(64)
  let fadeBias = $state(42)

  function addCue() {
    cues.unshift({
      id: `cue-${cueCounter}`,
      label: `New cue ${cueCounter}`,
      group: 'Utility',
      notes: 'Fresh stack card ready for timing and focus edits.',
      color: '#d79cff',
      duration: 20,
      intensity: 50,
      focus: 62,
      armed: true,
    })
    cueCounter += 1
  }

  function duplicateCue(id: string) {
    const index = cues.findIndex((cue) => cue.id === id)
    if (index === -1) return

    const cue = cues[index]
    cues.splice(index + 1, 0, {
      ...cue,
      id: `cue-${cueCounter}`,
      label: `${cue.label} Copy`,
      armed: false,
    })
    cueCounter += 1
  }

  function removeCue(id: string) {
    if (cues.length === 1) return
    const index = cues.findIndex((cue) => cue.id === id)
    if (index === -1) return
    cues.splice(index, 1)
  }

  function moveCue(id: string, direction: -1 | 1) {
    if (sortMode !== 'manual') return

    const index = cues.findIndex((cue) => cue.id === id)
    const targetIndex = index + direction

    if (index === -1 || targetIndex < 0 || targetIndex >= cues.length) return

    const [cue] = cues.splice(index, 1)
    cues.splice(targetIndex, 0, cue)
  }

  const visibleCues = $derived.by(() => {
    const list = showOnlyArmed ? cues.filter((cue) => cue.armed) : [...cues]

    if (sortMode === 'manual') return list

    const sorted = [...list]
    sorted.sort((left, right) => {
      if (sortMode === 'intensity') {
        return right.intensity - left.intensity || right.focus - left.focus
      }

      if (sortMode === 'focus') {
        return right.focus - left.focus || right.intensity - left.intensity
      }

      return right.duration - left.duration || right.intensity - left.intensity
    })

    return sorted
  })

  const armedCount = $derived(visibleCues.filter((cue) => cue.armed).length)
  const totalRuntime = $derived(visibleCues.reduce((sum, cue) => sum + cue.duration, 0))
  const leadCue = $derived(visibleCues.find((cue) => cue.armed) ?? visibleCues[0])
  const nextCues = $derived(visibleCues.filter((cue) => cue.id !== leadCue?.id).slice(0, 3))

  const stageMultiplier = $derived.by(() => {
    if (stageMode === 'standby') return 0.72
    if (stageMode === 'rehearsal') return 0.88
    return 1
  })

  const stageChannels = $derived.by(() => {
    if (!leadCue) {
      return [
        { id: 'wash', label: 'Wash', value: 0, accent: '#8df6ff' },
        { id: 'key', label: 'Key', value: 0, accent: '#ffc76b' },
        { id: 'fx', label: 'FX', value: 0, accent: '#8bffcb' },
      ]
    }

    return [
      {
        id: 'wash',
        label: 'Wash',
        value: clamp(Math.round((leadCue.intensity * 0.72 + masterLift * 0.28) * stageMultiplier)),
        accent: leadCue.color,
      },
      {
        id: 'key',
        label: 'Key',
        value: clamp(Math.round((leadCue.focus * 0.76 + masterLift * 0.18 + fadeBias * 0.06) * stageMultiplier)),
        accent: '#ffc76b',
      },
      {
        id: 'fx',
        label: 'FX',
        value: clamp(Math.round((leadCue.intensity * 0.34 + fadeBias * 0.66) * stageMultiplier)),
        accent: '#8bffcb',
      },
    ]
  })

  const stageSummary = $derived.by(() => {
    if (!leadCue) return 'No cues available.'
    if (stageMode === 'standby') return `Cueframe is holding on ${leadCue.label} with reduced output.`
    if (stageMode === 'rehearsal') return `Cueframe is rehearsing ${leadCue.label} with moderated lift.`
    return `Cueframe is driving ${leadCue.label} as the live lead cue.`
  })

  const liveNotes = $derived.by(() => {
    const notes = []

    if (sortMode !== 'manual') {
      notes.push({
        id: 'auto',
        label: 'Auto-stack active',
        text: `Cards are currently reordering by ${sortMode}. Drag-style manual order is paused.`,
        accent: '#8df6ff',
      })
    }

    if (armedCount <= 2) {
      notes.push({
        id: 'armed',
        label: 'Thin stack',
        text: 'Only a small number of cues are armed, so transitions may feel abrupt.',
        accent: '#ff9c87',
      })
    }

    if (leadCue && leadCue.intensity >= 80) {
      notes.push({
        id: 'hot',
        label: 'Hot lead cue',
        text: `${leadCue.label} is running bright enough to dominate the current stage mix.`,
        accent: '#ffc76b',
      })
    }

    if (leadCue && leadCue.focus >= 84) {
      notes.push({
        id: 'tight',
        label: 'Tight lock',
        text: `${leadCue.label} is keeping a clean center lock with strong focus discipline.`,
        accent: '#7ea6ff',
      })
    }

    return notes.length
      ? notes
      : [
          {
            id: 'baseline',
            label: 'Balanced stack',
            text: 'No single cue is overwhelming the board right now.',
            accent: '#8bffcb',
          },
        ]
  })
</script>

<div class="relative min-h-screen overflow-hidden">
  <div
    class="pointer-events-none absolute -left-24 -top-28 h-[24rem] w-[24rem] rounded-full bg-[rgba(87,151,255,0.32)] blur-[90px]"
  ></div>
  <div
    class="pointer-events-none absolute right-[-8rem] top-48 h-[26rem] w-[26rem] rounded-full bg-[rgba(255,199,107,0.22)] blur-[90px]"
  ></div>
  <div
    class="pointer-events-none absolute bottom-[-10rem] left-[34%] h-[22rem] w-[22rem] rounded-full bg-[rgba(139,255,203,0.2)] blur-[90px]"
  ></div>

  <main
    class="relative mx-auto grid w-full max-w-[1380px] gap-5 px-4 pb-12 pt-5 max-[900px]:pt-3 max-[640px]:gap-3.5 max-[640px]:px-3"
  >
    <section
      class="rounded-[28px] border border-white/10 bg-[rgba(10,18,29,0.78)] p-[1.35rem] shadow-[0_28px_70px_rgba(0,0,0,0.34)] backdrop-blur-[22px] max-[640px]:rounded-[22px] max-[640px]:p-4"
    >
      <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Svelte cue stack editor</p>

      <div class="mt-4 flex items-start justify-between gap-6 max-[1024px]:grid max-[1024px]:gap-4">
        <div class="max-w-[68ch] min-w-0">
          <h1
            class="m-0 mb-3 text-[clamp(3rem,6.2vw,5rem)] leading-[0.92] tracking-[-0.05em] text-white max-[640px]:text-[2.5rem]"
          >
            Cueframe
          </h1>
          <p class="m-0 text-[1.02rem] leading-[1.65] text-cue-soft">
            A small editing surface built to show one of Svelte's most satisfying strengths:
            reorder a list, tweak a few live values, and let the interface restack itself without
            heavy plumbing or animation glue.
          </p>
        </div>

        <div
          class="grid min-w-[290px] max-w-[340px] gap-1 rounded-[22px] border border-white/15 bg-white/[0.035] p-4 max-[1024px]:min-w-0 max-[1024px]:max-w-none"
        >
          <span class="w-fit rounded-full bg-cue-accent/12 px-3 py-1 font-mono text-[0.72rem] text-cue-accent"
            >{sortModes.find((mode) => mode.id === sortMode)?.label}</span
          >
          <strong class="text-[1.1rem] text-white">{leadCue?.label ?? 'No lead cue'}</strong>
          <span class="text-cue-muted">{armedCount} armed · {totalRuntime}s on stack</span>
          <p class="m-0 text-cue-muted">{stageSummary}</p>
        </div>
      </div>
    </section>

    <section
      class="grid items-start gap-5 xl:[grid-template-columns:minmax(280px,320px)_minmax(0,1fr)]"
    >
      <aside
        class="grid gap-4 rounded-[28px] border border-white/10 bg-[rgba(10,18,29,0.78)] p-5 shadow-[0_28px_70px_rgba(0,0,0,0.34)] backdrop-blur-[22px] xl:row-span-2 max-[640px]:rounded-[22px] max-[640px]:p-4"
      >
        <div class="grid gap-1.5">
          <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Stack mode</p>
          <h2 class="m-0 text-[1.28rem] tracking-[-0.02em] text-white">Choose the reorder rule</h2>
        </div>

        <div class="grid gap-3">
          {#each sortModes as mode}
            <button
              class={`w-full rounded-[20px] border border-white/10 bg-white/[0.03] p-[0.95rem] text-left transition duration-200 hover:-translate-y-0.5 hover:border-white/20 ${
                sortMode === mode.id
                  ? 'bg-[linear-gradient(180deg,rgba(255,255,255,0.08),rgba(255,255,255,0.04))] shadow-[inset_0_0_0_1px_rgba(141,246,255,0.95)]'
                  : ''
              }`}
              onclick={() => (sortMode = mode.id)}
            >
              <div class="flex items-center justify-between gap-4">
                <strong class="text-white">{mode.label}</strong>
                <span class="font-mono text-cue-muted">{mode.id}</span>
              </div>
              <p class="mt-2 m-0 leading-[1.55] text-cue-muted">{mode.note}</p>
            </button>
          {/each}
        </div>

        <div class="grid gap-3 rounded-[22px] border border-white/10 bg-white/[0.03] p-4">
          <div class="flex items-center justify-between gap-4 max-[420px]:grid">
            <div>
              <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Master rig</p>
              <h3 class="m-0 mt-1 text-lg text-white">Board trim</h3>
            </div>

            <label class="flex items-center gap-2 text-sm text-cue-muted max-[420px]:justify-self-start">
              <input type="checkbox" bind:checked={showOnlyArmed} />
              Armed only
            </label>
          </div>

          <CueSlider bind:value={masterLift} label="Master lift" hint="Overall stage energy." accent="#8df6ff" />
          <CueSlider bind:value={fadeBias} label="Fade bias" hint="How much movement reaches the FX lane." accent="#ffc76b" />
        </div>

        <div class="grid gap-3 rounded-[22px] border border-white/10 bg-white/[0.03] p-4">
          <div class="grid gap-1.5">
            <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Stage mode</p>
            <h3 class="m-0 text-lg text-white">Output posture</h3>
          </div>

          <div class="grid grid-cols-3 gap-2 max-[420px]:grid-cols-1">
            {#each stageModes as mode}
              <button
                class={`rounded-2xl border border-white/10 px-3 py-2 text-sm transition duration-200 ${
                  stageMode === mode.id
                    ? 'bg-white/12 text-white shadow-[inset_0_0_0_1px_rgba(141,246,255,0.95)]'
                    : 'bg-white/[0.03] text-cue-muted hover:border-white/20'
                }`}
                onclick={() => (stageMode = mode.id)}
              >
                {mode.label}
              </button>
            {/each}
          </div>

          <button
            class="rounded-[18px] border border-white/10 bg-white/[0.03] px-4 py-3 text-left text-sm text-cue-soft transition duration-200 hover:-translate-y-0.5 hover:border-white/20"
            onclick={addCue}
          >
            Add cue to the stack
          </button>
        </div>
      </aside>

      <section
        class="grid gap-4 rounded-[28px] border border-white/10 bg-[rgba(10,18,29,0.78)] p-5 shadow-[0_28px_70px_rgba(0,0,0,0.34)] backdrop-blur-[22px] xl:col-start-2 max-[640px]:rounded-[22px] max-[640px]:p-4"
      >
        <div class="flex items-start justify-between gap-4 max-[1024px]:grid">
          <div>
            <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Live stage</p>
            <h2 class="m-0 mt-1.5 text-[1.28rem] tracking-[-0.02em] text-white">
              Preview the active cue stack
            </h2>
          </div>

          <div
            class="grid min-w-[180px] gap-1 rounded-[18px] border border-white/15 bg-white/[0.03] p-4 text-right font-mono max-[1024px]:min-w-0 max-[1024px]:text-left"
          >
            <span class="text-cue-muted">Lead cue</span>
            <strong class="text-[1.1rem] text-white">{leadCue?.label ?? 'None'}</strong>
            <small class="text-cue-muted">{stageMode}</small>
          </div>
        </div>

        <div
          class="relative overflow-hidden rounded-[26px] border border-white/15 bg-[linear-gradient(180deg,rgba(255,255,255,0.03),rgba(255,255,255,0.01))] p-4"
        >
          {#if leadCue}
            <div
              class="absolute inset-[10%_14%] rounded-full blur-[52px]"
              style={`background: radial-gradient(circle, ${leadCue.color}55 0%, transparent 70%);`}
              transition:fade={{ duration: 260 }}
            ></div>
          {/if}

          <div class="relative grid gap-4 rounded-[22px] border border-white/10 bg-[#08121c]/80 p-5">
            <div class="flex items-start justify-between gap-4 max-[780px]:grid">
              <div class="min-w-0">
                <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Current output</p>
                <h3 class="m-0 mt-1.5 break-words text-2xl text-white">{leadCue?.label ?? 'Cue stack empty'}</h3>
                <p class="m-0 mt-2 max-w-[54ch] break-words leading-[1.65] text-cue-soft">
                  {leadCue?.notes ?? 'Add or arm a cue to see the stage surface respond.'}
                </p>
              </div>

              <div class="grid gap-1 rounded-[18px] border border-white/10 bg-white/[0.03] p-4 font-mono">
                <span class="text-cue-muted">{leadCue?.group ?? 'No group'}</span>
                <strong class="text-white">{leadCue?.duration ?? 0}s hold</strong>
                <small class="text-cue-muted">{leadCue?.armed ? 'Armed for output' : 'Preview only'}</small>
              </div>
            </div>

            <div class="grid gap-3">
              {#each stageChannels as channel}
                <div class="grid gap-2 rounded-[18px] border border-white/10 bg-white/[0.03] p-4">
                  <div class="flex items-center justify-between gap-4">
                    <span class="text-cue-muted">{channel.label}</span>
                    <strong class="font-mono text-white">{channel.value}%</strong>
                  </div>
                  <div class="h-2 overflow-hidden rounded-full bg-white/10">
                    <div
                      class="h-full rounded-full transition-[width] duration-300"
                      style={`width:${channel.value}%; background: linear-gradient(90deg, ${channel.accent}, rgba(255,255,255,0.96));`}
                    ></div>
                  </div>
                </div>
              {/each}
            </div>

            <div class="grid gap-3 [grid-template-columns:repeat(auto-fit,minmax(150px,1fr))]">
              {#each nextCues as cue}
                <article
                  class="rounded-[18px] border border-white/10 bg-white/[0.03] p-4"
                  transition:fly={{ y: 10, duration: 220 }}
                >
                  <span class="font-mono text-xs uppercase tracking-[0.2em] text-cue-muted">{cue.group}</span>
                  <strong class="mt-2 block break-words text-white">{cue.label}</strong>
                  <p class="m-0 mt-1.5 break-words leading-[1.55] text-cue-muted">{cue.duration}s · {cue.intensity}% intensity</p>
                </article>
              {/each}
            </div>
          </div>
        </div>

        <div
          class="flex items-center justify-between gap-4 rounded-[20px] border border-white/12 bg-white/[0.03] p-4 max-[1024px]:grid"
        >
          <div>
            <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">
              Why this feels like Svelte
            </p>
            <p class="mt-1.5 m-0 leading-[1.65] text-cue-soft">
              Change a slider while auto-stack is on and the whole queue reorders immediately with
              `animate:flip`, while the stage preview recomputes from the same live state.
            </p>
          </div>

          <code
            class="max-w-full rounded-full bg-white/[0.05] px-3 py-2 font-mono text-[0.78rem] whitespace-nowrap text-cue-accent max-[640px]:whitespace-normal"
            >$state + bind:value + $derived + animate:flip</code
          >
        </div>
      </section>

      <aside
        class="grid gap-4 rounded-[28px] border border-white/10 bg-[rgba(10,18,29,0.78)] p-5 shadow-[0_28px_70px_rgba(0,0,0,0.34)] backdrop-blur-[22px] xl:col-start-2 xl:row-start-2 max-[640px]:rounded-[22px] max-[640px]:p-4"
      >
        <div class="grid gap-1.5">
          <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Cue stack</p>
          <h2 class="m-0 text-[1.28rem] tracking-[-0.02em] text-white">Edit and restack live</h2>
        </div>

        <div class="grid gap-3">
          {#each visibleCues as cue, index (cue.id)}
            <article
              class="grid gap-4 rounded-[20px] border border-white/12 bg-white/[0.03] p-4"
              style={`box-shadow: inset 0 0 0 1px ${cue.armed ? `${cue.color}90` : 'rgba(255,255,255,0.03)'};`}
              animate:flip={{ duration: 360 }}
            >
              <div class="grid gap-4 lg:grid-cols-[minmax(0,1fr)_auto]">
                <div class="flex min-w-0 items-start gap-3">
                  <span
                    class="grid min-h-9 min-w-9 place-items-center rounded-2xl text-sm font-mono text-white"
                    style={`background: linear-gradient(180deg, ${cue.color}, rgba(255,255,255,0.08));`}
                    >{index + 1}</span
                  >
                  <div class="min-w-0">
                    <div class="flex flex-wrap items-center gap-2">
                      <strong class="break-words text-white">{cue.label}</strong>
                      <span class="rounded-full bg-white/[0.05] px-2.5 py-1 font-mono text-[0.72rem] text-cue-muted"
                        >{cue.group}</span
                      >
                      <span
                        class={`rounded-full px-2.5 py-1 text-[0.72rem] font-medium ${
                          cue.armed ? 'bg-cue-accent/12 text-cue-accent' : 'bg-white/[0.05] text-cue-muted'
                        }`}
                        >{cue.armed ? 'Armed' : 'Muted'}</span
                      >
                    </div>
                    <p class="m-0 mt-1.5 break-words leading-[1.55] text-cue-muted">{cue.notes}</p>
                  </div>
                </div>

                <div class="flex flex-wrap gap-2 lg:max-w-[16rem] lg:justify-end">
                  <button
                    class="inline-flex min-w-[5.75rem] items-center justify-center rounded-xl border border-white/10 bg-white/[0.03] px-3 py-2 text-sm text-cue-soft transition duration-200 hover:border-white/20 disabled:cursor-not-allowed disabled:opacity-45"
                    disabled={sortMode !== 'manual'}
                    onclick={() => moveCue(cue.id, -1)}
                  >
                    Move up
                  </button>
                  <button
                    class="inline-flex min-w-[5.75rem] items-center justify-center rounded-xl border border-white/10 bg-white/[0.03] px-3 py-2 text-sm text-cue-soft transition duration-200 hover:border-white/20 disabled:cursor-not-allowed disabled:opacity-45"
                    disabled={sortMode !== 'manual'}
                    onclick={() => moveCue(cue.id, 1)}
                  >
                    Move down
                  </button>
                  <button
                    class="inline-flex min-w-[5.75rem] items-center justify-center rounded-xl border border-white/10 bg-white/[0.03] px-3 py-2 text-sm text-cue-soft transition duration-200 hover:border-white/20"
                    onclick={() => duplicateCue(cue.id)}
                  >
                    Duplicate
                  </button>
                  <button
                    class="inline-flex min-w-[5.75rem] items-center justify-center rounded-xl border border-white/10 bg-white/[0.03] px-3 py-2 text-sm text-cue-soft transition duration-200 hover:border-white/20"
                    onclick={() => removeCue(cue.id)}
                  >
                    Remove
                  </button>
                </div>
              </div>

              <div class="grid gap-3 [grid-template-columns:repeat(auto-fit,minmax(200px,1fr))] max-[420px]:grid-cols-1">
                <CueSlider bind:value={cue.intensity} label="Intensity" hint="How bright this cue should read." accent={cue.color} />
                <CueSlider bind:value={cue.focus} label="Focus" hint="How tight the center lock should stay." accent="#8df6ff" />
                <label class="grid gap-3 rounded-[20px] border border-white/10 bg-white/[0.03] p-[0.95rem]">
                  <div class="flex items-start justify-between gap-4">
                    <div>
                      <span class="block text-sm font-semibold text-white">Duration</span>
                      <small class="mt-1 block leading-6 text-cue-muted">Seconds held in the running stack.</small>
                    </div>
                    <strong class="font-mono text-sm text-white">{cue.duration}s</strong>
                  </div>
                  <input class="cue-range w-full" type="range" bind:value={cue.duration} min="8" max="90" step="1" style={`--accent:${cue.color}; --fill:${Math.round(((cue.duration - 8) / 82) * 100)}%;`} />
                </label>
              </div>

              <div class="flex items-center justify-between gap-4 rounded-[18px] border border-white/10 bg-white/[0.03] px-4 py-3 max-[760px]:grid">
                <label class="flex items-center gap-2 text-sm text-cue-soft">
                  <input type="checkbox" bind:checked={cue.armed} />
                  Armed for output
                </label>

                <input
                  class="min-w-0 flex-1 rounded-2xl border border-white/10 bg-[#0b1520] px-3 py-2 text-sm text-white placeholder:text-cue-muted max-[760px]:w-full"
                  bind:value={cue.label}
                  placeholder="Cue label"
                />
              </div>
            </article>
          {/each}
        </div>

        <div class="grid gap-3">
          <p class="m-0 text-[0.72rem] uppercase tracking-[0.2em] text-cue-muted">Live notes</p>

          <div class="grid gap-3">
            {#each liveNotes as note (note.id)}
              <article
                class="rounded-[20px] border border-white/12 bg-white/[0.03] p-4"
                transition:fly={{ y: 10, duration: 240 }}
              >
                <strong class="block" style={`color:${note.accent};`}>{note.label}</strong>
                <p class="m-0 mt-1 leading-[1.55] text-cue-muted">{note.text}</p>
              </article>
            {/each}
          </div>
        </div>
      </aside>
    </section>
  </main>
</div>
