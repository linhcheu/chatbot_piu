<template>
	<div class="page-root">
		<div class="brand-side">
			<div class="brand-logo">A</div>
		</div>

		<div class="card-side">
			<div class="card">
				<h2 class="card-title">Create an account</h2>
				<p class="card-sub">Sign up to start using ChatPIU</p>

				<form @submit.prevent="onSubmit" class="form">
					<div class="row two">
						<div class="field">
							<label>First Name</label>
							<input v-model="form.firstName" type="text" placeholder="First name" />
						</div>
						<div class="field">
							<label>Last Name</label>
							<input v-model="form.lastName" type="text" placeholder="Last name" />
						</div>
					</div>

					<div class="field">
						<label>Username</label>
						<input v-model="form.username" type="text" placeholder="Username" />
						<p v-if="errors.username" class="error">{{ errors.username }}</p>
					</div>

					<div class="field">
						<label>Email</label>
						<input v-model="form.email" type="email" placeholder="you@example.com" />
						<p v-if="errors.email" class="error">{{ errors.email }}</p>
					</div>

					<div class="row two">
						<div class="field">
							<label>Password</label>
							<input v-model="form.password" type="password" placeholder="Password" />
							<p v-if="errors.password" class="error">{{ errors.password }}</p>
						</div>
						<div class="field">
							<label>Confirm Password</label>
							<input v-model="form.confirm" type="password" placeholder="Confirm password" />
							<p v-if="errors.confirm" class="error">{{ errors.confirm }}</p>
						</div>
					</div>

					<div class="row">
						<NuxtLink to="/login" class="link muted">Already have an account?</NuxtLink>
						<button class="btn-primary" type="submit">Sign up</button>
					</div>
				</form>
			</div>
		</div>
	</div>
</template>

<script setup lang="ts">
import { reactive } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const form = reactive({ firstName: '', lastName: '', username: '', email: '', password: '', confirm: '' })
const errors = reactive<{ username?: string; email?: string; password?: string; confirm?: string }>({})

function validate() {
	errors.username = undefined
	errors.email = undefined
	errors.password = undefined
	errors.confirm = undefined
	let ok = true
	if (!form.username || form.username.length < 3) { errors.username = 'Username must be at least 3 chars'; ok = false }
	if (!form.email || !/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(form.email)) { errors.email = 'Enter a valid email'; ok = false }
	if (!form.password || form.password.length < 6) { errors.password = 'Password must be at least 6 chars'; ok = false }
	if (form.password !== form.confirm) { errors.confirm = 'Passwords do not match'; ok = false }
	return ok
}

function onSubmit() {
	if (!validate()) return
	// Frontend-only: pretend success and go to dashboard
	router.push({ path: '/dashboard' })
}
</script>

<style scoped>
.page-root{display:flex;min-height:100vh;background:#2f3180;color:#222}
.brand-side{flex:0 0 320px;display:flex;align-items:center;justify-content:center}
.brand-logo{width:160px;height:160px;border-radius:8px;background:#fff;color:#2f3180;display:flex;align-items:center;justify-content:center;font-size:64px;font-weight:700}
.card-side{flex:1;display:flex;align-items:center;justify-content:center}
.card{width:900px;background:#fff;border-radius:16px;padding:36px;box-shadow:0 6px 30px rgba(0,0,0,0.12)}
.card-title{margin:0;font-size:22px;color:#2f3180}
.card-sub{margin:6px 0 18px;color:#666}
.form{display:flex;flex-direction:column;gap:14px}
.row.two{display:flex;gap:18px}
.row{display:flex;justify-content:space-between;align-items:center}
.field{flex:1}
.field label{display:block;font-size:12px;color:#9aa0b4;margin-bottom:6px}
.field input{width:100%;padding:12px 14px;border:1px solid #e6e6ee;border-radius:10px}
.btn-primary{background:#1f6fff;color:#fff;border:none;padding:10px 22px;border-radius:20px;cursor:pointer}
.link{color:#1f6fff;text-decoration:none}
.muted{color:#6b6f83}
.error{color:#c0392b;font-size:13px;margin-top:6px}

@media (max-width:900px){
	.page-root{flex-direction:column}
	.brand-side{flex:0 0 auto;padding:18px}
	.card{width:94%;margin:auto}
	.row.two{flex-direction:column}
}
</style>