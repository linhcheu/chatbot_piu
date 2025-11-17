<template>
	<div class="dashboard-root">
		<aside class="sidebar">
			<div class="brand">ChatPIU</div>
			<nav class="nav">
				<NuxtLink to="/dashboard" class="nav-item active">Chat</NuxtLink>
				<NuxtLink to="/profile" class="nav-item">Profile</NuxtLink>
				<NuxtLink to="/settings" class="nav-item">Settings</NuxtLink>
			</nav>

			<div class="profile-mini">
				<div class="avatar">LM</div>
				<div class="meta">
					<div class="name">Linhcheu Meng</div>
					<NuxtLink to="/login" class="logout" @click.native.prevent="logout">Logout</NuxtLink>
				</div>
			</div>
		</aside>

		<main class="main">
			<header class="topbar">
				<h3>Chat</h3>
				<div class="top-actions">
					<NuxtLink to="/settings" class="btn small">Settings</NuxtLink>
				</div>
			</header>

			<section class="chat-area">
				<div class="messages" ref="messagesRef">
					<div v-for="(m, i) in messages" :key="i" :class="['message', m.sender]">
						<div class="bubble">{{ m.text }}</div>
						<div class="time">{{ m.time }}</div>
					</div>
				</div>

				<form class="composer" @submit.prevent="sendMessage">
					<input v-model="input" type="text" placeholder="Type a message — try 'hi'" />
					<button class="btn" type="submit">Send</button>
				</form>
			</section>
		</main>
	</div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, nextTick } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const messagesRef = ref<HTMLElement | null>(null)
const input = ref('')

const messages = reactive<Array<{ sender: 'user'|'bot'; text: string; time: string }>>([
	{ sender: 'bot', text: 'Welcome to ChatPIU — say hi to get started!', time: timeNow() }
])

function timeNow() { return new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }

function scrollToBottom() {
	nextTick(() => {
		if (!messagesRef.value) return
		messagesRef.value.scrollTop = messagesRef.value.scrollHeight
	})
}

onMounted(() => { scrollToBottom() })

function sendMessage() {
	const text = input.value && input.value.trim()
	if (!text) return
	messages.push({ sender: 'user', text, time: timeNow() })
	input.value = ''
	scrollToBottom()

	// Fake bot reply
	setTimeout(() => {
		const reply = generateReply(text)
		messages.push({ sender: 'bot', text: reply, time: timeNow() })
		scrollToBottom()
	}, 700)
}

function generateReply(text: string) {
	const t = text.toLowerCase()
	if (t.includes('hi') || t.includes('hello')) return 'Hello! How can I help you today?'
	if (t.includes('help')) return 'Sure — tell me what you need help with.'
	if (t.includes('price')) return 'Pricing starts at $9/month. Would you like a trial?'
	return "I'm a demo bot — try asking 'help' or say 'hello'."
}

function logout() {
	// Frontend-only: navigate to login
	router.push({ path: '/login' })
}
</script>

<style scoped>
.dashboard-root{display:flex;min-height:100vh;background:#f5f7fb;color:#1f2340}
.sidebar{width:260px;background:#2f3180;color:#fff;padding:28px;display:flex;flex-direction:column;justify-content:space-between}
.brand{font-size:20px;font-weight:700;margin-bottom:20px}
.nav{display:flex;flex-direction:column;gap:12px}
.nav-item{color:rgba(255,255,255,0.9);text-decoration:none;padding:10px;border-radius:8px}
.nav-item.active{background:rgba(255,255,255,0.06)}
.profile-mini{display:flex;gap:12px;align-items:center}
.avatar{width:48px;height:48px;border-radius:8px;background:#fff;color:#2f3180;display:flex;align-items:center;justify-content:center;font-weight:700}
.meta .name{font-size:14px}
.logout{color:rgba(255,255,255,0.8);font-size:13px;text-decoration:none}

.main{flex:1;display:flex;flex-direction:column}
.topbar{display:flex;justify-content:space-between;align-items:center;padding:18px 24px;border-bottom:1px solid #eef2fb}
.chat-area{display:flex;flex-direction:column;flex:1;padding:24px}
.messages{flex:1;overflow:auto;padding:12px;display:flex;flex-direction:column;gap:12px}
.message{display:flex;flex-direction:column;max-width:70%}
.message.user{align-self:flex-end;text-align:right}
.message.bot{align-self:flex-start;text-align:left}
.bubble{background:#fff;padding:12px 14px;border-radius:12px;box-shadow:0 2px 10px rgba(31,35,64,0.06)}
.message.user .bubble{background:#1f6fff;color:#fff}
.time{font-size:11px;color:#9aa0b4;margin-top:6px}
.composer{display:flex;gap:12px;padding:12px;border-top:1px solid #eef2fb}
.composer input{flex:1;padding:12px 14px;border-radius:12px;border:1px solid #e6e9f2}
.btn{background:#1f6fff;color:#fff;border:none;padding:10px 14px;border-radius:10px;cursor:pointer}
.btn.small{padding:6px 10px;border-radius:8px}

@media (max-width:900px){
	.sidebar{width:100%;display:flex;flex-direction:row;justify-content:space-between;align-items:center}
	.main{padding-top:12px}
	.dashboard-root{flex-direction:column}
}
</style>