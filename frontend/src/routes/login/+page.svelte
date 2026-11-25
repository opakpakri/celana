<script>
	import { goto } from '$app/navigation';
	import { apiFetch } from '$lib/api.js';
	import { authStore } from '$lib/stores/authStore.js';
	import {
		WashingMachine,
		Mail,
		Lock,
		ArrowRight,
		Eye,
		EyeOff,
		TrendingUp,
		Receipt,
		ShieldCheck
	} from 'lucide-svelte';

	let email = '';
	let password = '';
	let showPassword = false;
	let loading = false;
	let error = '';

	async function handleLogin() {
		error = '';
		loading = true;
		try {
			const res = await apiFetch('/auth/login', {
				method: 'POST',
				body: JSON.stringify({ email, password })
			});
			authStore.setSession(res.token, res.user);
			goto('/');
		} catch (err) {
			error = err.message;
		} finally {
			loading = false;
		}
	}
</script>

<div class="min-h-screen lg:grid lg:grid-cols-2">
	<!-- Panel Kiri: Hero Banner Biru Laundry dengan Tali Jemuran & Pakaian Bersih -->
	<div class="relative flex flex-col justify-between overflow-hidden bg-gradient-to-br from-[#0284C7] via-[#0369A1] to-[#075985] px-6 py-10 sm:px-12 lg:px-14 xl:px-16 text-white">
		<!-- Background Glows & Ambiance -->
		<div class="pointer-events-none absolute -left-20 -top-20 h-96 w-96 rounded-full bg-white/10 blur-3xl animate-pulse-glow"></div>
		<div class="pointer-events-none absolute -bottom-20 -right-20 h-96 w-96 rounded-full bg-black/15 blur-3xl animate-pulse-glow-delayed"></div>

		<!-- Tali Jemuran & Pakaian Bersih (Clothesline Scene di Banner Kiri) -->
		<div class="pointer-events-none relative w-full h-40 select-none">
			<svg
				viewBox="0 0 700 150"
				class="w-full h-full drop-shadow-md"
				preserveAspectRatio="xMidYMin meet"
				fill="none"
			>
				<!-- Kawat Tali Jemuran Melengkung Alami -->
				<path
					d="M -30,26 Q 350,58 730,26"
					stroke="rgba(255, 255, 255, 0.75)"
					stroke-width="2"
					stroke-linecap="round"
					stroke-dasharray="6 3"
				/>

				<!-- 1. KAOS T-SHIRT BERSIH (X=110, Y=38) -->
				<g class="garment-1" style="transform-origin: 110px 38px;">
					<!-- Jepitan Kayu 1 (Kiri) -->
					<rect x="96" y="30" width="3.5" height="15" rx="1" fill="#F59E0B" />
					<!-- Jepitan Kayu 2 (Kanan) -->
					<rect x="120" y="30" width="3.5" height="15" rx="1" fill="#F59E0B" />
					<!-- Kaos Putih Bersih Segar -->
					<path
						d="M 94,38 L 101,44 C 105,41 115,41 119,44 L 126,38 L 139,46 L 132,58 L 127,55 L 127,82 L 93,82 L 93,55 L 88,58 L 81,46 Z"
						fill="#FFFFFF"
						class="drop-shadow-sm"
					/>
					<!-- Detail Kerah & Garis Lipatan -->
					<path d="M 101,44 C 105,41 115,41 119,44" stroke="#0284C7" stroke-width="1.8" stroke-linecap="round" />
					<path d="M 104,50 L 104,78 M 116,50 L 116,78" stroke="#E2E8F0" stroke-width="1" stroke-dasharray="2 2" />
				</g>

				<!-- 2. CELANA PANJANG / JEANS (X=260, Y=52) -->
				<g class="garment-2" style="transform-origin: 260px 52px;">
					<!-- Jepitan Kayu Pinggang Celana -->
					<rect x="244" y="44" width="3.5" height="15" rx="1" fill="#FBBF24" />
					<rect x="272" y="44" width="3.5" height="15" rx="1" fill="#FBBF24" />
					<!-- Celana Denim Indigo -->
					<path
						d="M 241,52 L 279,52 L 275,110 L 264,110 L 260,74 L 256,110 L 245,110 Z"
						fill="#1E3A8A"
						class="drop-shadow-sm"
					/>
					<!-- Jahitan Celana & Saku -->
					<path d="M 241,59 L 279,59" stroke="#93C5FD" stroke-width="1.5" />
					<path d="M 246,64 Q 252,68 255,64" stroke="#60A5FA" stroke-width="1" />
					<path d="M 274,64 Q 268,68 265,64" stroke="#60A5FA" stroke-width="1" />
					<path d="M 260,59 L 260,74" stroke="#93C5FD" stroke-width="1" />
				</g>

				<!-- 3. HANDUK TEAL BERGARIS (X=430, Y=52) -->
				<g class="garment-3" style="transform-origin: 430px 52px;">
					<!-- Jepitan Kayu Handuk -->
					<rect x="414" y="44" width="3.5" height="15" rx="1" fill="#F59E0B" />
					<rect x="442" y="44" width="3.5" height="15" rx="1" fill="#F59E0B" />
					<!-- Handuk Bersih -->
					<rect x="410" y="52" width="40" height="52" rx="2.5" fill="#0D9488" class="drop-shadow-sm" />
					<rect x="410" y="88" width="40" height="3.5" fill="#5EEAD4" opacity="0.9" />
					<rect x="410" y="94" width="40" height="1.8" fill="#CCFBF1" opacity="0.95" />
					<!-- Serat Kain Handuk -->
					<line x1="415" y1="59" x2="445" y2="59" stroke="#14B8A6" stroke-width="1" stroke-dasharray="2 2" />
					<line x1="415" y1="68" x2="445" y2="68" stroke="#14B8A6" stroke-width="1" stroke-dasharray="2 2" />
					<line x1="415" y1="77" x2="445" y2="77" stroke="#14B8A6" stroke-width="1" stroke-dasharray="2 2" />
				</g>

				<!-- 4. KEMEJA DI HANGER (X=580, Y=38) -->
				<g class="garment-4" style="transform-origin: 580px 38px;">
					<!-- Kait Hanger Kawat Mengait Pas di Tali Y=38 -->
					<path
						d="M 577,38 C 575,33 576,29 580,29 C 584,29 585,32 584,36 L 580,45"
						stroke="#E2E8F0"
						stroke-width="2.2"
						stroke-linecap="round"
						fill="none"
					/>
					<!-- Segitiga Hanger Kayu -->
					<path
						d="M 580,45 L 560,54 L 600,54 Z"
						stroke="#E2E8F0"
						stroke-width="1.8"
						stroke-linejoin="round"
						fill="#FDE68A"
					/>
					<!-- Kemeja Putih Berkerah -->
					<path
						d="M 564,52 L 571,49 L 580,53 L 589,49 L 596,52 L 606,60 L 599,68 L 594,64 L 594,92 L 566,92 L 566,64 L 561,68 L 554,60 Z"
						fill="#FFFFFF"
						class="drop-shadow-sm"
					/>
					<path d="M 571,49 L 580,56 L 589,49" stroke="#0284C7" stroke-width="1.8" fill="none" stroke-linejoin="round" />
					<circle cx="580" cy="63" r="1.2" fill="#0284C7" />
					<circle cx="580" cy="72" r="1.2" fill="#0284C7" />
					<circle cx="580" cy="81" r="1.2" fill="#0284C7" />
				</g>

				<!-- Kilauan Bersih di Sekitar Jemuran -->
				<path d="M 180,32 L 182,25 L 184,32 L 191,34 L 184,36 L 182,43 L 180,36 L 173,34 Z" fill="#FDE047" opacity="0.9" class="animate-pulse" />
				<path d="M 505,28 L 507,22 L 509,28 L 515,30 L 509,32 L 507,38 L 505,32 L 499,30 Z" fill="#BAE6FD" opacity="0.9" class="animate-pulse" />
			</svg>
		</div>

		<!-- Gelembung Sabun 3D Melayang di Panel Kiri -->
		<div class="pointer-events-none absolute inset-0 overflow-hidden select-none">
			<div class="bubble left-[8%] top-[30%] h-14 w-14 animate-bubble-1"></div>
			<div class="bubble left-[82%] top-[34%] h-16 w-16 animate-bubble-2"></div>
			<div class="bubble bottom-[24%] left-[12%] h-18 w-18 animate-bubble-3"></div>
			<div class="bubble bottom-[12%] right-[16%] h-12 w-12 animate-bubble-4"></div>
			<div class="bubble bottom-[38%] right-[8%] h-9 w-9 animate-bubble-5"></div>
		</div>

		<!-- Konten Teks & Poin Keunggulan -->
		<div class="relative z-10 my-auto max-w-lg space-y-6 pt-4 pb-8">
			<!-- Brand Title & Icon (Tanpa Kotak Pembungkus) -->
			<div class="flex items-center gap-3">
				<div class="flex h-10 w-10 items-center justify-center rounded-2xl bg-white/20 text-white shadow-xs backdrop-blur-sm border border-white/20">
					<WashingMachine class="h-5 w-5" />
				</div>
				<span class="text-sm font-bold tracking-wide text-white">CELANA – Cellix Laundry Management</span>
			</div>

			<!-- Main Headline -->
			<h1 class="text-3xl font-extrabold leading-tight text-white sm:text-4xl lg:text-[44px]">
				Bisnis laundry Anda, rapi di mana saja.
			</h1>

			<!-- 3 Poin Fitur Utama dengan Ikon Outline -->
			<div class="space-y-4 pt-2 text-sm sm:text-base text-white/95">
				<div class="flex items-center gap-3.5">
					<TrendingUp class="h-5 w-5 shrink-0 text-white/80" />
					<span>Pantau antrean pesanan & operasional secara langsung</span>
				</div>
				<div class="flex items-center gap-3.5">
					<Receipt class="h-5 w-5 shrink-0 text-white/80" />
					<span>Kelola nota kiloan/satuan, pelanggan, & WhatsApp otomatis</span>
				</div>
				<div class="flex items-center gap-3.5">
					<ShieldCheck class="h-5 w-5 shrink-0 text-white/80" />
					<span>Data setiap akun terpisah dan aman</span>
				</div>
			</div>
		</div>

		<!-- Footer kecil kiri -->
		<div class="relative z-10 text-xs text-white/60">
			© 2026 Celana Laundry System. All rights reserved.
		</div>
	</div>

	<!-- Panel Kanan: Form Login Workspace Card -->
	<div class="relative flex min-h-full items-center justify-center bg-[#F8FAFC] px-4 py-12 sm:px-6 lg:px-8 overflow-hidden">
		<!-- Subtle bubbles di panel kanan -->
		<div class="pointer-events-none absolute inset-0 overflow-hidden select-none">
			<div class="bubble right-[8%] top-[14%] h-14 w-14 animate-bubble-4"></div>
			<div class="bubble right-[12%] bottom-[12%] h-20 w-20 animate-bubble-1"></div>
			<div class="bubble left-[6%] bottom-[18%] h-10 w-10 animate-bubble-5"></div>
		</div>

		<div class="relative z-10 w-full max-w-md rounded-3xl border border-[#E2E8F0] bg-white p-8 sm:p-10 shadow-xl shadow-slate-200/50">
			<!-- Header Card: Brand Logo & Title (Sesuai Referensi) -->
			<div class="mb-8 flex items-center gap-3">
				<div class="flex h-11 w-11 items-center justify-center rounded-xl bg-[#0284C7] text-white shadow-sm">
					<WashingMachine class="h-6 w-6" />
				</div>
				<div>
					<h2 class="text-lg font-bold text-[#0F172A]">Celana</h2>
					<p class="text-xs text-[#64748B]">Cellix Laundry Management</p>
				</div>
			</div>

			<h3 class="text-2xl font-bold text-[#0F172A]">Masuk ke Workspace</h3>
			<p class="mt-1 text-sm text-[#64748B]">Kelola pesanan, layanan, dan operasional outlet Anda.</p>

			{#if error}
				<div class="mt-4 rounded-xl bg-[#FEE2E2] px-4 py-3 text-sm font-medium text-[#B91C1C]">
					{error}
				</div>
			{/if}

			<form on:submit|preventDefault={handleLogin} class="mt-6 space-y-4">
				<div>
					<label for="email" class="block text-sm font-semibold text-[#0F172A]">Email</label>
					<div class="relative mt-1.5">
						<Mail class="pointer-events-none absolute left-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-[#94A3B8]" />
						<input
							id="email"
							type="email"
							bind:value={email}
							required
							placeholder="nama@perusahaan.com"
							class="w-full rounded-xl border border-[#E2E8F0] bg-white py-2.5 pl-10 pr-4 text-sm text-[#0F172A] outline-none transition focus:border-[#0284C7] focus:ring-2 focus:ring-[#E0F2FE]"
						/>
					</div>
				</div>

				<div>
					<label for="password" class="block text-sm font-semibold text-[#0F172A]">Password</label>
					<div class="relative mt-1.5">
						<Lock class="pointer-events-none absolute left-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-[#94A3B8]" />
						{#if showPassword}
							<input
								id="password"
								type="text"
								bind:value={password}
								required
								placeholder="••••••••"
								class="w-full rounded-xl border border-[#E2E8F0] bg-white py-2.5 pl-10 pr-11 text-sm text-[#0F172A] outline-none transition focus:border-[#0284C7] focus:ring-2 focus:ring-[#E0F2FE]"
							/>
						{:else}
							<input
								id="password"
								type="password"
								bind:value={password}
								required
								placeholder="••••••••"
								class="w-full rounded-xl border border-[#E2E8F0] bg-white py-2.5 pl-10 pr-11 text-sm text-[#0F172A] outline-none transition focus:border-[#0284C7] focus:ring-2 focus:ring-[#E0F2FE]"
							/>
						{/if}
						<button
							type="button"
							on:click={() => (showPassword = !showPassword)}
							class="absolute right-3.5 top-1/2 -translate-y-1/2 text-[#94A3B8] hover:text-[#64748B] transition focus:outline-none"
							aria-label={showPassword ? 'Sembunyikan password' : 'Tampilkan password'}
						>
							{#if showPassword}
								<Eye class="h-4 w-4" />
							{:else}
								<EyeOff class="h-4 w-4" />
							{/if}
						</button>
					</div>
				</div>

				<button
					type="submit"
					disabled={loading}
					class="mt-2 flex w-full items-center justify-center gap-2 rounded-xl bg-[#0284C7] py-3 text-sm font-semibold text-white shadow-md shadow-sky-600/20 transition hover:bg-[#0369A1] disabled:opacity-60"
				>
					<span>{loading ? 'Memproses...' : 'Masuk'}</span>
					<ArrowRight class="h-4 w-4" />
				</button>
			</form>

			<p class="mt-8 text-center text-xs text-[#94A3B8]">
				Pendaftaran akun baru hanya dapat dibuat oleh Admin.
			</p>
		</div>
	</div>
</div>

<style>
	/* Animasi ayunan pakaian pada kawat jemuran */
	@keyframes sway1 {
		0%, 100% { transform: rotate(-2deg); }
		50% { transform: rotate(2.5deg); }
	}
	@keyframes sway2 {
		0%, 100% { transform: rotate(2.2deg); }
		50% { transform: rotate(-1.8deg); }
	}
	@keyframes sway3 {
		0%, 100% { transform: rotate(-1.5deg); }
		50% { transform: rotate(2deg); }
	}
	@keyframes sway4 {
		0%, 100% { transform: rotate(2deg); }
		50% { transform: rotate(-2.2deg); }
	}

	.garment-1 { animation: sway1 5.5s ease-in-out infinite; }
	.garment-2 { animation: sway2 6.2s ease-in-out infinite 0.4s; }
	.garment-3 { animation: sway3 5.8s ease-in-out infinite 1s; }
	.garment-4 { animation: sway4 6.8s ease-in-out infinite 0.7s; }

	/* Animasi gelembung melayang */
	@keyframes floatBubble {
		0%, 100% { transform: translateY(0px) scale(1); }
		50% { transform: translateY(-24px) scale(1.06); }
	}

	@keyframes pulseGlow {
		0%, 100% { opacity: 0.3; transform: scale(1); }
		50% { opacity: 0.6; transform: scale(1.1); }
	}

	.animate-pulse-glow { animation: pulseGlow 8s ease-in-out infinite; }
	.animate-pulse-glow-delayed { animation: pulseGlow 10s ease-in-out infinite 2.5s; }

	.animate-bubble-1 { animation: floatBubble 5.2s ease-in-out infinite; }
	.animate-bubble-2 { animation: floatBubble 4.4s ease-in-out infinite 0.8s; }
	.animate-bubble-3 { animation: floatBubble 6.1s ease-in-out infinite 1.6s; }
	.animate-bubble-4 { animation: floatBubble 3.9s ease-in-out infinite 0.4s; }
	.animate-bubble-5 { animation: floatBubble 5.8s ease-in-out infinite 1.2s; }

	/* Soap bubble 3D realistic glass style */
	.bubble {
		position: absolute;
		border-radius: 9999px;
		background: radial-gradient(circle at 35% 30%, rgba(255, 255, 255, 0.85), rgba(186, 230, 253, 0.4) 55%, rgba(56, 189, 248, 0.25) 100%);
		border: 1.5px solid rgba(255, 255, 255, 0.75);
		box-shadow: inset -4px -4px 10px rgba(14, 165, 233, 0.25), 0 8px 24px rgba(2, 132, 199, 0.08);
		pointer-events: none;
	}
	.bubble::after {
		content: '';
		position: absolute;
		top: 15%;
		left: 20%;
		width: 25%;
		height: 25%;
		border-radius: 9999px;
		background: radial-gradient(circle, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0));
	}
</style>
