<template>
	<div class="login-root">
				<div class="left-hero">
					<div class="logo-wrap">
						<!-- use Paragon Logo from public folder. Place `Paragon Logo.png` in /public -->
						<img :src="logoSrc" alt="Paragon Logo" class="paragon-logo"/>
					</div>
				</div>

		<div class="center-area">
			<div class="card">
				<div class="card-inner">
				<form @submit.prevent="onSubmit" class="card-form">
					<div class="inputs">
						<div class="input-row">
							<span class="icon">
								<!-- user icon -->
								<svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 12a4 4 0 100-8 4 4 0 000 8zm0 2c-4 0-8 2-8 4v2h16v-2c0-2-4-4-8-4z" fill="#9aa0b4"/></svg>
							</span>
							<input id="identifier" v-model="form.identifier" type="text" placeholder="Username or email" />
						</div>

						<div class="input-row">
							<span class="icon">
								<!-- lock icon -->
								<svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M6 10V8a6 6 0 1112 0v2" stroke="#9aa0b4" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/><rect x="4" y="10" width="16" height="10" rx="2" stroke="#9aa0b4" stroke-width="1.2"/></svg>
							</span>
							<input :type="showPassword ? 'text' : 'password'" id="password" v-model="form.password" placeholder="Password" />
							<button type="button" class="eye" @click="toggleShow" :aria-pressed="showPassword">
								<svg v-if="!showPassword" width="18" height="18" viewBox="0 0 24 24"><path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z" fill="#bfc6d9"/><circle cx="12" cy="12" r="3" fill="#bfc6d9"/></svg>
								<svg v-else width="18" height="18" viewBox="0 0 24 24"><path d="M13.875 18.825A10.05 10.05 0 0112 19c-6 0-10-7-10-7a18.63 18.63 0 014.3-5.02" stroke="#bfc6d9" stroke-width="1.2" fill="none"/><path d="M3 3l18 18" stroke="#bfc6d9" stroke-width="1.4"/></svg>
							</button>
						</div>

						<div class="remember-row">
							<label class="remember">
								<input type="checkbox" v-model="form.remember" />
								<span class="checkmark" aria-hidden="true">✔</span>
								Remember Me
							</label>
							<NuxtLink to="/signup" class="signup-link">SIGN UP →</NuxtLink>
						</div>
					</div>

					<div class="form-actions">
						<NuxtLink to="/forgot-password" class="forgot">Forgot Password?</NuxtLink>
						<button type="submit" class="login-btn">LOGIN</button>
					</div>
						</form>
						</div>
					</div>
		</div>
	</div>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const form = reactive({ identifier: '', password: '', remember: true })
const showPassword = ref(false)
// path to Paragon logo in public folder (place `Paragon Logo.png` into /public)
const logoSrc = '/Paragon Logo.png'

function toggleShow() { showPassword.value = !showPassword.value }

function validate() {
	// minimal styling-only validation
	return form.identifier && form.identifier.trim().length >= 3 && form.password && form.password.length >= 6
}

function onSubmit() {
	if (!validate()) {
		// simple inline feedback could be added; keep frontend-only
		return
	}
	router.push({ path: '/dashboard' })
}
</script>

<style scoped>
.login-root{display:flex;min-height:100vh;background:#2f3180;align-items:center;justify-content:center}
.login-root, .login-root *{font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
.left-hero{flex:0 0 auto;display:flex;align-items:center;justify-content:flex-end;margin-right:18px}
.logo-wrap{padding-left:4px;display:flex;align-items:center}
.paragon-logo{width:160px;height:auto;display:block;margin:0}

.center-area{display:flex;align-items:center;justify-content:center;padding:28px 24px}
.card{width:740px;background:#fff;border-radius:12px;padding:24px 40px;box-shadow:0 8px 24px rgba(15,20,60,0.06);position:relative;min-height:340px;display:flex;align-items:center;justify-content:center}
.card-inner{width:98%;max-width:720px;display:flex;align-items:center;justify-content:center;padding-bottom:12px}
.card-form{width:100%}

/* Form inside the card */
.card-form{display:flex;flex-direction:column;gap:16px}
.inputs{padding:8px 0;display:flex;flex-direction:column;gap:10px}

.input-row{display:flex;align-items:center;gap:12px;background:transparent;border-radius:10px;padding:12px 14px;border:1px solid #e8edf8;width:100%}
.input-row + .input-row{margin-top:10px}
.input-row .icon{display:flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:6px;background:transparent;opacity:0.95}
.input-row input{flex:1;border:0;outline:none;padding:12px 6px;font-size:15px;color:#1b1f34;background:transparent}

.input-row .eye{background:transparent;border:0;cursor:pointer;padding:6px;margin-left:8px}

.remember-row{display:flex;align-items:center;justify-content:space-between;margin-top:8px}
.remember{display:flex;align-items:center;gap:10px;color:#6b6f83;font-weight:500}
.remember input{display:none}
.checkmark{display:inline-flex;width:28px;height:28px;border-radius:999px;border:2px solid rgba(207,214,234,1);align-items:center;justify-content:center;background:#fff;color:#1f6fff;font-size:14px;transition:background-color 350ms ease,border-color 350ms ease,color 300ms ease,transform 200ms ease,box-shadow 350ms ease;box-shadow:0 6px 18px rgba(31,35,255,0.04)}
/* when checked: background and border smoothly turn green and the tick fades to white; when unchecked the stroke is blurred and tick is blue */
.remember input:checked + .checkmark{background:#28a745;border-color:#28a745;color:#fff;transform:scale(1.02);box-shadow:none}

.signup-link{color:#1f2375;font-weight:700;text-decoration:none}

.form-actions{display:flex;align-items:center;justify-content:space-between;margin-top:12px}
.forgot{color:#9aa0b4;text-decoration:underline}
.login-btn{background:#1f6fff;color:#fff;border:0;padding:12px 28px;border-radius:999px;font-weight:700;cursor:pointer}

/* responsive */
@media (max-width:1000px){
	.left-hero{display:none}
	.card{width:92%;padding:28px}
}

</style>