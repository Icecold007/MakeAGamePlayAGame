<script>
	const CATEGORIES = [
		{
			key: 'card_games',
			title: 'Card Games',
			shortDesc: 'Design a game powered by decks, hands, drafting, bluffing, or quick combos.',
			examples: 'Trick-taking, set collection, social deduction, party card games',
			details:
				'Blank index cards and markers are all you need. Focus on snappy turns, readable card text, and fun player interaction.',
			accent: 'text-[#00C3E3]'
		},
		{
			key: 'board_games',
			title: 'Board Games',
			shortDesc: 'Build a shared tabletop world with paths, zones, territories, or grids.',
			examples: 'Race games, area control, cooperative adventures, tile-laying',
			details:
				'Sketch your board on chart paper or cardboard and use coins, tokens, or paper cutouts as pieces.',
			accent: 'text-[#FF4554]'
		},
		{
			key: 'dice_games',
			title: 'Dice Games',
			shortDesc: 'Create fast, tactile games built around probability, risk, and lucky rolls.',
			examples: 'Push-your-luck, roll-and-write, dice drafting, combo builders',
			details:
				'Great for quick prototyping—pair a handful of dice with a simple score sheet or a few special rules.',
			accent: 'text-[#FFD166]'
		},
		{
			key: 'strategy_games',
			title: 'Strategy Games',
			shortDesc: 'Craft a game of tough choices, planning ahead, and outsmarting the table.',
			examples: 'Abstract duels, resource management, tactical skirmishes, engine builders',
			details:
				'Keep the ruleset tight so players spend their energy thinking about clever moves rather than reading a manual.',
			accent: 'text-[#06D6A0]'
		}
	];

	const DYNAMICS = [
		{
			title: 'Goals',
			desc: 'How can a player or team win?',
			accent: 'text-[#FF4554]'
		},
		{
			title: 'Challenge',
			desc: "What obstacles might you put in the player's way to make reaching the goal fun and interesting?",
			accent: 'text-[#00C3E3]'
		},
		{
			title: 'Core Mechanics',
			desc: 'What core actions or moves does the player do to power the play of the game?',
			accent: 'text-[#FFD166]'
		},
		{
			title: 'Components',
			desc: 'What parts make up the materials of play?',
			accent: 'text-[#06D6A0]'
		},
		{
			title: 'Rules',
			desc: 'What relationships define what a player can and cannot do in the game?',
			accent: 'text-[#FF4554]'
		},
		{
			title: 'Space',
			desc: 'Where does the game take place, and how does that space affect the game?',
			accent: 'text-[#00C3E3]'
		}
	];

	let expandedCategory = $state(null);
</script>

<main class="min-h-screen bg-[#0A0C10] px-6 text-[#F4F6FA] md:px-12 lg:px-20">
	<div class="mx-auto max-w-4xl">
		<section class="border-b border-white/10 pt-28 pb-24">
			<p class="mb-6 text-xs tracking-[0.2em] text-[#00C3E3] uppercase slashed-zero">
				27 December 2026 · AlwaysBeCooking, Narengi Tiniali · 4:00 PM – 10:00 PM
			</p>
			<h1 class="font-display mb-8 text-5xl leading-[1.02] font-bold tracking-tight sm:text-7xl">
				MAKE A GAME.<br />
				<span class="text-[#FF4554]">PLAY A GAME.</span>
			</h1>
			<p class="max-w-[60ch] text-lg leading-relaxed text-[#A1A7B8] sm:text-xl">
				A tabletop-only creative evening. Spend an hour or two building a physical game from
				scratch—then spend the rest of the night explaining your rules, playtesting everyone else's
				creations, and playing your favorite tabletop games.
			</p>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">About the Evening</h2>
			<div class="max-w-[65ch] space-y-5 leading-relaxed text-[#B4BAC9] md:col-span-8">
				<p>
					<strong class="text-white">Make a Game, Play a Game</strong> is for anyone who's ever thought,
					"I could make a game out of this." A lofi tabletop jam with no wifi, agents, experience, just
					pens, cards, dice and a slightly unhinged idea worth playtesting.
				</p>
				<p>
					Prototype something playable in 60 to 120 minutes and spend the rest of the 6-hour evening
					teaching, playing and hanging out. Have a favorite board or card game at home? Feel free
					to bring it along for the tables.
				</p>
			</div>
		</section>

		<section id="categories" class="border-b border-white/10 py-20">
			<h2 class="font-display mb-10 text-2xl font-semibold">Tabletop Categories</h2>
			<div class="divide-y divide-white/10 border-y border-white/10">
				{#each CATEGORIES as cat, i}
					<button
						type="button"
						class="w-full cursor-pointer py-7 text-left transition-colors hover:bg-white/[0.02] focus:outline-none"
						onclick={() => (expandedCategory = expandedCategory === cat.key ? null : cat.key)}
					>
						<div class="flex items-baseline justify-between gap-4">
							<div class="flex items-baseline gap-5">
								<span class="text-sm slashed-zero {cat.accent}">0{i + 1}</span>
								<h3 class="font-display text-2xl font-semibold text-white">{cat.title}</h3>
							</div>
							<span class="text-sm text-[#A1A7B8]">
								{expandedCategory === cat.key ? 'Less −' : 'Explore +'}
							</span>
						</div>
						<p class="mt-2 ml-10 max-w-[65ch] text-[#A1A7B8]">{cat.shortDesc}</p>
						{#if expandedCategory === cat.key}
							<div class="mt-4 ml-10 max-w-[65ch] space-y-2 text-sm text-[#C8CEDB]">
								<p><strong class="text-white">Examples:</strong> {cat.examples}</p>
								<p class="text-[#9CA3B5]">{cat.details}</p>
							</div>
						{/if}
					</button>
				{/each}
			</div>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<div class="md:col-span-4">
				<h2 class="font-display text-2xl font-semibold">Dynamics of the Game</h2>
				<p class="mt-3 text-sm leading-relaxed text-[#7E8596]">
					Six building blocks to help you shape your tabletop game from scratch.
				</p>
			</div>
			<div class="max-w-[65ch] space-y-8 md:col-span-8">
				{#each DYNAMICS as item, i}
					<div>
						<h3 class="font-display mb-1 text-xl font-semibold {item.accent}">
							<span class="mr-2 text-sm slashed-zero opacity-75">0{i + 1}</span>{item.title}
						</h3>
						<p class="leading-relaxed text-[#B4BAC9]">{item.desc}</p>
					</div>
				{/each}
			</div>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">How It Works</h2>
			<ol class="max-w-[65ch] space-y-5 text-[#B4BAC9] md:col-span-8">
				<li>
					<span class="mr-3 text-[#00C3E3] slashed-zero">01</span><strong class="text-white">
						Register
					</strong> — Register now, then come solo or team up at the event.
				</li>
				<li>
					<span class="mr-3 text-[#00C3E3] slashed-zero">02</span><strong class="text-white">
						Pick a Format
					</strong> — Choose Card, Board, Dice, or Strategy and sketch out the six dynamics.
				</li>
				<li>
					<span class="mr-3 text-[#00C3E3] slashed-zero">03</span><strong class="text-white">
						Make Your Game (60–120 Mins)
					</strong> — Prototype a playable version using simple physical materials.
				</li>
				<li>
					<span class="mr-3 text-[#00C3E3] slashed-zero">04</span><strong class="text-white">
						Explain & Play (Rest of the Evening)
					</strong> — Teach your rules, playtest what everyone else made, and break out any tabletop games
					brought to the table.
				</li>
			</ol>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">Event Details</h2>
			<dl class="grid gap-x-8 gap-y-6 sm:grid-cols-2 md:col-span-8">
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Date</dt>
					<dd class="text-lg text-white slashed-zero">27 December 2026</dd>
				</div>
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Venue</dt>
					<dd class="text-lg text-white">AlwaysBeCooking, Narengi Tiniali</dd>
				</div>
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Time</dt>
					<dd class="text-lg text-white slashed-zero">4:00 PM – 10:00 PM</dd>
				</div>
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Duration</dt>
					<dd class="text-lg text-white slashed-zero">6 Hours</dd>
				</div>
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Time to Make</dt>
					<dd class="text-lg text-white slashed-zero">60 – 120 Mins</dd>
				</div>
				<div>
					<dt class="mb-1 text-xs tracking-widest text-[#7E8596] uppercase">Explain & Play</dt>
					<dd class="text-lg text-white">Rest of the Evening</dd>
				</div>
			</dl>
		</section>

		<section class="grid gap-8 border-b border-white/10 py-20 md:grid-cols-12">
			<h2 class="font-display text-2xl font-semibold md:col-span-4">Good to Know</h2>
			<div class="max-w-[65ch] space-y-5 leading-relaxed text-[#B4BAC9] md:col-span-8">
				<p>
					<strong class="text-white">No registration required.</strong> Just drop in at 4:00 PM, grab
					a seat, and start sketching.
				</p>
				<p>
					<strong class="text-white">Bring your own games.</strong> Got a favorite card, dice, or board
					game you want to share? Bring it along for the open play tables.
				</p>
				<p>
					<strong class="text-white">Keep it rough and playable.</strong> Stick figures and hand-drawn
					cards beat unfinished artwork—aim for something you can explain in two minutes and play right
					away.
				</p>
				<p>
					<strong class="text-white">Bring your favorite supplies.</strong> Feel free to bring pens, markers,
					index cards, dice, or craft bits if you have them.
				</p>
			</div>
		</section>

		<section class="py-28 text-center">
			<h2 class="font-display mb-5 text-4xl font-bold sm:text-6xl">
				YOUR IDEA. YOUR TABLE.<br /><span class="text-[#FF4554]"> YOUR NIGHT. </span>
			</h2>
			<p class="mx-auto max-w-md text-[#A1A7B8]">
				No registration. No screens. Just show up at 4:00 PM, make something playable, and play
				until 10:00 PM.
			</p>
		</section>
	</div>
</main>
