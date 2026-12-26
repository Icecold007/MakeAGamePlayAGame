<script lang="ts">
	const GAMEPLAN = [
		{
			time: '6:00 PM',
			title: 'Arrive & Pick a Format',
			desc: 'Come solo or team up. Grab a table and pick Card, Board, Dice, or Strategy.',
			accent: 'text-[#00C3E3]'
		},
		{
			time: '6:15 – 7:45 PM',
			title: 'Make It (60–90 mins)',
			desc: 'Prototype from scratch or remix an existing game using paper, cards, dice, and markers. Rough beats polished.',
			accent: 'text-[#FF4554]'
		},
		{
			time: '7:45 – 10:00 PM',
			title: 'Explain & Play',
			desc: "Teach your rules in two minutes, play everyone's creations, and break out any favorite games brought along.",
			accent: 'text-[#06D6A0]'
		}
	];

	const CATEGORIES = [
		{
			title: 'Card Games',
			desc: 'Decks, hands, bluffing, or quick combos.',
			accent: 'text-[#00C3E3]'
		},
		{
			title: 'Board Games',
			desc: 'Paths, grids, territories, and shared maps.',
			accent: 'text-[#FF4554]'
		},
		{
			title: 'Dice Games',
			desc: 'Probability, risk, and lucky rolls.',
			accent: 'text-[#FFD166]'
		},
		{
			title: 'Strategy Games',
			desc: 'Tough choices, planning ahead, and outsmarting the table.',
			accent: 'text-[#06D6A0]'
		}
	];

	const DYNAMICS = [
		{ title: 'Goal', desc: 'How can a player or team win?', accent: 'text-[#FF4554]' },
		{
			title: 'Challenge',
			desc: "What obstacles might you put in the player's way to make reaching the goal fun and interesting?",
			accent: 'text-[#00C3E3]'
		},
		{
			title: 'Core Mechanics',
			desc: 'What do you actually do on a turn or what moves does the player make to play of the game?',
			accent: 'text-[#FFD166]'
		},
		{
			title: 'Components',
			desc: 'What parts make up the materials of play?',
			accent: 'text-[#06D6A0]'
		},
		{
			title: 'Rules',
			desc: ' What a player can and cannot do in the game?',
			accent: 'text-[#FF4554]'
		},
		{
			title: 'Space',
			desc: 'Where does play happen, and why does it matter?',
			accent: 'text-[#00C3E3]'
		}
	];

	const EXAMPLES = {
		remix: {
			label: 'Remix: Tic-Tac-Toe',
			subtitle: 'Take a game you know apart—then swap one rule to make it yours.',
			accent: 'border-[#FFD166] text-[#FFD166]',
			callout: 'border-[#FFD166] bg-[#FFD166]/[0.08] text-[#FFD166]',
			twistLabel: 'The Twist',
			twist: 'Once you have 3 marks down, your oldest mark disappears on your next turn.',
			parts: [
				{ title: 'Goal', text: 'Get three of your marks in a row.', accent: 'text-[#FF4554]' },
				{
					title: 'Challenge',
					text: 'Your opponent is trying to block you.',
					accent: 'text-[#00C3E3]'
				},
				{ title: 'Core Mechanics', text: 'Place a mark, and block.', accent: 'text-[#FFD166]' },
				{ title: 'Components', text: 'Paper and a pen.', accent: 'text-[#06D6A0]' },
				{
					title: 'Rules',
					text: 'Take turns. One mark each turn, in an empty square only.',
					accent: 'text-[#FF4554]'
				},
				{ title: 'Space', text: 'A 3×3 grid.', accent: 'text-[#00C3E3]' }
			]
		},
		scratch: {
			label: 'From Scratch: Quick Bluff',
			subtitle: 'Build something new by filling in the same six pieces.',
			accent: 'border-[#00C3E3] text-[#00C3E3]',
			callout: 'border-[#00C3E3] bg-[#00C3E3]/[0.08] text-[#00C3E3]',
			twistLabel: 'Keep It Light',
			twist: 'Sketch numbers on index cards—no art needed to start playtesting.',
			parts: [
				{
					title: 'Goal',
					text: 'Be the first player to get rid of all your cards.',
					accent: 'text-[#FF4554]'
				},
				{
					title: 'Challenge',
					text: 'Others can call "Bluff!" if they think you are lying.',
					accent: 'text-[#00C3E3]'
				},
				{
					title: 'Core Mechanics',
					text: 'Play cards face-down, declare a value, or challenge a play.',
					accent: 'text-[#FFD166]'
				},
				{
					title: 'Components',
					text: '20–30 index cards numbered 1–5 and a marker.',
					accent: 'text-[#06D6A0]'
				},
				{
					title: 'Rules',
					text: 'Play 1–2 cards face-down per turn. Caught lying? Pick up the whole pile.',
					accent: 'text-[#FF4554]'
				},
				{
					title: 'Space',
					text: 'A single center discard pile where everyone plays.',
					accent: 'text-[#00C3E3]'
				}
			]
		}
	} as const;

	let activeExample: keyof typeof EXAMPLES = $state('remix');
</script>

<main class="min-h-screen bg-[#0A0C10] px-6 text-[#F4F6FA] md:px-12 lg:px-20">
	<div class="mx-auto max-w-4xl">
		<section class="border-b border-white/10 pt-28 pb-24">
			<p class="mb-6 text-xs tracking-[0.2em] text-[#00C3E3] uppercase slashed-zero">
				27 Dec 2026 · AlwaysBeCooking, Narengi Tiniali · 6 PM – 10 PM
			</p>
			<h1 class="font-display mb-8 text-5xl leading-[1.02] font-bold tracking-tight sm:text-7xl">
				MAKE A GAME.<br />
				<span class="text-[#FF4554]">PLAY A GAME.</span>
			</h1>
			<p class="max-w-[55ch] text-lg leading-relaxed text-[#A1A7B8] sm:text-xl">
				A lo-fi, screen-free tabletop night. Build a game (or modify an old one), then spend the
				rest of the evening playing it together.
			</p>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">The Gameplan</h2>
			<ol class="max-w-[65ch] space-y-8 md:col-span-8">
				{#each GAMEPLAN as step}
					<div>
						<p
							class="mb-1 text-xs font-semibold tracking-widest uppercase slashed-zero {step.accent}"
						>
							{step.time}
						</p>
						<h3 class="font-display mb-1 text-xl font-semibold text-white">{step.title}</h3>
						<p class="leading-relaxed text-[#B4BAC9]">{step.desc}</p>
					</div>
				{/each}
			</ol>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">Good to Know</h2>
			<ul class="max-w-[65ch] space-y-4 leading-relaxed text-[#B4BAC9] md:col-span-8">
				<li>
					<strong class="text-white">Registration:</strong> Required—show up by 6:00 PM ready to sketch.
				</li>
				<li>
					<strong class="text-white">Bring(Optional):</strong> Any favorites you want to bring along.
				</li>
				<!-- <li>
					<strong class="text-white">BYOG:</strong> Got a go-to board or card game? Bring it for open
					play.
				</li> -->
			</ul>
		</section>

		<section id="categories" class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">Tabletop Categories</h2>
			<ul class="divide-y divide-white/10 border-y border-white/10 md:col-span-8">
				{#each CATEGORIES as cat, i}
					<li class="flex flex-col gap-1 py-5 sm:flex-row sm:items-baseline sm:gap-5">
						<div class="flex items-baseline gap-4 sm:w-52 sm:shrink-0">
							<span class="text-sm slashed-zero {cat.accent}">0{i + 1}</span>
							<h3 class="font-display text-xl font-semibold text-white">{cat.title}</h3>
						</div>
						<p class="ml-8 text-[#A1A7B8] sm:ml-0">{cat.desc}</p>
					</li>
				{/each}
			</ul>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<div class="md:col-span-4">
				<h2 class="font-display text-2xl font-semibold">The six parts of a game</h2>
				<p class="mt-2 text-sm leading-relaxed text-[#7E8596]">
					Answer these six questions and you have a playable game.
				</p>
			</div>
			<dl class="grid gap-x-8 gap-y-6 sm:grid-cols-2 md:col-span-8">
				{#each DYNAMICS as item}
					<div>
						<dt class="font-display mb-1 text-lg font-semibold {item.accent}">{item.title}</dt>
						<dd class="text-sm leading-relaxed text-[#B4BAC9]">{item.desc}</dd>
					</div>
				{/each}
			</dl>
		</section>

		<section class="border-b border-white/10 py-20">
			<div class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
				<div>
					<h2 class="font-display text-2xl font-semibold text-white">See It in Action</h2>
					<p class="mt-1 text-sm text-[#7E8596]">{EXAMPLES[activeExample].subtitle}</p>
				</div>

				<div class="inline-flex w-fit gap-2 rounded-lg border border-white/10 bg-white/[0.03] p-1">
					{#each Object.entries(EXAMPLES) as [key, ex]}
						<button
							type="button"
							onclick={() => (activeExample = key as keyof typeof EXAMPLES)}
							class="cursor-pointer rounded-md px-3 py-1.5 text-xs font-semibold tracking-wider uppercase transition-colors {activeExample ===
							key
								? `border ${ex.accent} bg-white/[0.06]`
								: 'border border-transparent text-[#9CA3B5] hover:text-white'}"
						>
							{ex.label}
						</button>
					{/each}
				</div>
			</div>

			<dl class="grid gap-x-10 divide-y divide-white/10 border-y border-white/10 sm:grid-cols-2">
				{#each EXAMPLES[activeExample].parts as part}
					<div class="py-5">
						<dt class="font-display mb-1 text-base font-semibold {part.accent}">{part.title}</dt>
						<dd class="text-sm leading-relaxed text-[#C8CEDB]">{part.text}</dd>
					</div>
				{/each}
			</dl>

			<div class="mt-6 rounded-r-lg border-l-4 px-5 py-4 {EXAMPLES[activeExample].callout}">
				<p class="mb-1 text-xs font-bold tracking-[0.18em] uppercase">
					{EXAMPLES[activeExample].twistLabel}
				</p>
				<p class="text-base font-medium text-white">
					{EXAMPLES[activeExample].twist}
				</p>
			</div>
		</section>

		<section class="py-28 text-center">
			<h2 class="font-display mb-5 text-4xl font-bold sm:text-6xl">
				YOUR IDEA. YOUR TABLE.<br /><span class="text-[#FF4554]">YOUR NIGHT.</span>
			</h2>
			<p class="mx-auto max-w-md text-[#A1A7B8]">
				No Wi-Fi. No experience needed. Just show up and play.
			</p>
		</section>
	</div>
</main>
