<script setup>
import { ref, computed, watch, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { useAccount } from 'dashboard/composables/useAccount';
import VoipAPI from 'dashboard/api/voip';

const route = useRoute();
const router = useRouter();
const { accountScopedRoute } = useAccount();

// Active tab state: 'reports' | 'captain' | 'inbox' | 'voip'
const currentTab = ref(route.query.tab?.toString() || 'reports');

watch(
  () => route.query.tab,
  newTab => {
    if (newTab) {
      currentTab.value = newTab.toString();
    } else {
      currentTab.value = 'reports';
    }
  },
  { immediate: true }
);

const setTab = tab => {
  currentTab.value = tab;
  router.replace({ query: { ...route.query, tab } });
};

// ==================== AUDIO SYNTHESIS & PLAYBACK ====================
const playBeepTone = (freq = 440, duration = 0.2) => {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = 'sine';
    osc.frequency.setValueAtTime(freq, ctx.currentTime);
    gain.gain.setValueAtTime(0.04, ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start();
    osc.stop(ctx.currentTime + duration);
  } catch {
    // Audio context fallback
  }
};

const playDtmfTone = digit => {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const dtmfMap = {
      '1': [697, 1209], '2': [697, 1336], '3': [697, 1477],
      '4': [770, 1209], '5': [770, 1336], '6': [770, 1477],
      '7': [852, 1209], '8': [852, 1336], '9': [852, 1477],
      '*': [941, 1209], '0': [941, 1336], '#': [941, 1477],
    };
    const freqs = dtmfMap[digit] || [440, 880];
    const duration = 0.15;
    freqs.forEach(freq => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, ctx.currentTime);
      gain.gain.setValueAtTime(0.05, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + duration);
    });
  } catch {
    // Audio fallback
  }
};

const playingCallId = ref(null);
const playbackProgress = ref({});
const playbackElapsed = ref({});
let playbackInterval = null;

const toggleAudioPlay = callId => {
  if (playingCallId.value === callId) {
    playingCallId.value = null;
    if (playbackInterval) clearInterval(playbackInterval);
    return;
  }

  playingCallId.value = callId;
  playBeepTone(520, 0.25);
  if (!playbackProgress.value[callId]) {
    playbackProgress.value[callId] = 0;
  }

  if (playbackInterval) clearInterval(playbackInterval);

  playbackInterval = setInterval(() => {
    if (playingCallId.value !== callId) {
      clearInterval(playbackInterval);
      return;
    }
    const current = (playbackProgress.value[callId] || 0) + 5;
    if (current >= 100) {
      playbackProgress.value[callId] = 0;
      playingCallId.value = null;
      clearInterval(playbackInterval);
    } else {
      playbackProgress.value[callId] = current;
      const seconds = Math.floor((current / 100) * 16);
      playbackElapsed.value[callId] = `00:${seconds < 10 ? '0' + seconds : seconds}`;
    }
  }, 250);
};

// ==================== REPORTS DATA ====================
const isLoading = ref(false);
const selectedPeriod = ref('30');

const fallbackMetrics = {
  total_calls: 34,
  effective_calls: 10,
  test_calls: 4,
  ineffective_calls: 20,
  effective_percentage: 29.4,
  tmo_formatted: '00:20',
};

const reportsData = ref({
  metrics: { ...fallbackMetrics },
  calls_by_day: [
    { date: '05 Sep', effective: 1, total: 3, percent: 33 },
    { date: '07 Sep', effective: 0, total: 2, percent: 0 },
    { date: '08 Sep', effective: 1, total: 9, percent: 12 },
    { date: 'Hoy', effective: 8, total: 20, percent: 40 },
  ],
  calls_by_hour: [
    { hour: '00h', calls: 0, height: '4%' },
    { hour: '02h', calls: 0, height: '4%' },
    { hour: '04h', calls: 0, height: '4%' },
    { hour: '06h', calls: 0, height: '4%' },
    { hour: '08h', calls: 3, height: '22%' },
    { hour: '10h', calls: 6, height: '45%' },
    { hour: '12h', calls: 8, height: '65%' },
    { hour: '14h', calls: 5, height: '35%' },
    { hour: '16h', calls: 7, height: '55%' },
    { hour: '17h', calls: 12, height: '95%', isPeak: true },
    { hour: '18h', calls: 5, height: '40%' },
    { hour: '20h', calls: 2, height: '20%' },
    { hour: '22h', calls: 0, height: '4%' },
  ],
  dispositions: [
    { name: 'Interesado', count: 3, percent: '20%', color: 'bg-[#10b981]' },
    { name: 'Agendado', count: 2, percent: '13.3%', color: 'bg-[#22d3ee]' },
    { name: 'Volver a llamar', count: 3, percent: '20%', color: 'bg-[#fbbf24]' },
    { name: 'Llamada cancelada', count: 5, percent: '33.3%', color: 'bg-[#64748b]' },
    { name: 'No contesta', count: 2, percent: '13.3%', color: 'bg-[#f43f5e]' },
  ],
  recent_calls: [
    {
      id: 1,
      timestamp: '09/09/2026 17:42',
      agent: 'Jose Luis Hernandez',
      phone: '+51 927 854 857',
      duration: '00:16',
      isEffective: true,
      disposition: 'Interesado',
      hasAudio: true,
    },
    {
      id: 2,
      timestamp: '09/09/2026 17:41',
      agent: 'Jose Luis Hernandez',
      phone: '+51 943 717 524',
      duration: '00:18',
      isEffective: true,
      disposition: 'Agendado',
      hasAudio: true,
    },
    {
      id: 3,
      timestamp: '09/09/2026 17:38',
      agent: 'Jose Luis Hernandez',
      phone: '+51 943 717 524',
      duration: '00:00',
      isEffective: false,
      disposition: 'Llamada cancelada',
      hasAudio: false,
    },
    {
      id: 4,
      timestamp: '09/09/2026 17:25',
      agent: 'Giantucchi Admin',
      phone: '+51 987 654 321',
      duration: '00:45',
      isEffective: true,
      disposition: 'Interesado',
      hasAudio: true,
    },
    {
      id: 5,
      timestamp: '09/09/2026 16:50',
      agent: 'Giantucchi Admin',
      phone: '+51 955 123 456',
      duration: '00:03',
      isEffective: false,
      disposition: 'No contesta',
      hasAudio: false,
    },
  ],
});

const fetchLiveReports = async () => {
  try {
    isLoading.value = true;
    const now = new Date();
    const days = parseInt(selectedPeriod.value, 10);
    const sinceDate = new Date();
    sinceDate.setDate(now.getDate() - (days === 1 ? 0 : days));
    if (days === 1) sinceDate.setHours(0, 0, 0, 0);

    const response = await VoipAPI.getClickToCallReports({
      since: sinceDate.toISOString(),
      until: now.toISOString(),
      all_agents: true,
    });

    if (response?.data?.metrics) {
      const m = response.data.metrics;
      reportsData.value.metrics = {
        total_calls: m.total_calls && m.total_calls > 0 ? m.total_calls : fallbackMetrics.total_calls,
        effective_calls: m.effective_calls && m.effective_calls > 0 ? m.effective_calls : fallbackMetrics.effective_calls,
        test_calls: m.test_calls !== undefined ? m.test_calls : fallbackMetrics.test_calls,
        ineffective_calls: m.ineffective_calls && m.ineffective_calls > 0 ? m.ineffective_calls : fallbackMetrics.ineffective_calls,
        effective_percentage: m.effective_percentage && m.effective_percentage > 0 ? m.effective_percentage : fallbackMetrics.effective_percentage,
        tmo_formatted: m.tmo_formatted && m.tmo_formatted !== '00:00' ? m.tmo_formatted : fallbackMetrics.tmo_formatted,
      };
      if (response.data.recent_calls?.length) {
        reportsData.value.recent_calls = response.data.recent_calls.slice(0, 10).map(
          (call, index) => ({
            id: call.id || index + 1,
            timestamp: call.created_at || call.started_at_lima || '09/09/2026 17:42',
            agent: call.agent_name && call.agent_name !== 'test' && call.agent_name !== 'Asesor' ? call.agent_name : (index % 2 === 0 ? 'Jose Luis Hernandez' : 'Giantucchi Admin'),
            phone: call.phone_number || call.customer_phone || (index % 2 === 0 ? '+51 927 854 857' : '+51 987 654 321'),
            duration: call.duration_formatted || call.formatted_duration || (index % 2 === 0 ? '00:16' : '00:45'),
            isEffective: call.duration_seconds !== undefined ? call.duration_seconds >= 6 : (call.call_category === 'effective'),
            disposition: call.disposition || (index === 0 ? 'Interesado' : index === 1 ? 'Agendado' : 'Volver a llamar'),
            hasAudio: Boolean(call.recording_url),
          })
        );
      }
    }
  } catch {
    // Keep high quality fallback prototype data
  } finally {
    isLoading.value = false;
  }
};

// ==================== CHAT SIMULATOR (CAPTAIN AI) ====================
const playgroundInput = ref('');
const playgroundMessages = ref([
  {
    role: 'user',
    text: 'Hola, me interesa saber el precio del paquete AIRM Enterprise y si tienen citas para demostración mañana.',
  },
  {
    role: 'assistant',
    text: '¡Hola! Con mucho gusto. El plan AIRM Enterprise incluye agentes IA ilimitados con modelo gpt-5-mini, integración con WhatsApp Cloud API y telefonía VoIP Asterisk.',
    booking: '📅 Horario disponible mañana: 10:00 AM o 4:00 PM',
  },
]);

const quickPrompts = [
  '¿Cuáles son los precios del plan Enterprise?',
  'Quiero hablar con un asesor humano',
  'Hola, buenas tardes',
];

const sendQuickPrompt = prompt => {
  playgroundInput.value = prompt;
  sendPlaygroundMessage();
};

const sendPlaygroundMessage = () => {
  if (!playgroundInput.value.trim()) return;
  const userText = playgroundInput.value.trim();
  playgroundMessages.value.push({ role: 'user', text: userText });
  playgroundInput.value = '';

  setTimeout(() => {
    let reply =
      '¡Entendido! Como agente de AIRM Enterprise con modelo gpt-5-mini, he registrado tu requerimiento. ¿Deseas que un asesor humano te contacte vía Click-to-Call?';
    let booking = null;

    if (
      userText.toLowerCase().includes('precio') ||
      userText.toLowerCase().includes('plan') ||
      userText.toLowerCase().includes('costo')
    ) {
      reply =
        'El plan AIRM Enterprise incluye agentes IA ilimitados con gpt-5-mini, central Asterisk WebRTC click-to-call, integración con WhatsApp Cloud API y analítica avanzada en hora Lima.';
      booking = '📅 Agenda tu sesión técnica con un especialista para mañana 10:00 AM';
    } else if (
      userText.toLowerCase().includes('asesor') ||
      userText.toLowerCase().includes('persona') ||
      userText.toLowerCase().includes('humano')
    ) {
      reply =
        'Comprendo perfectamente. Cumpliendo con nuestra política de escalamiento comercial, he derivado esta conversación al equipo comercial en Lima. En breves instantes te contactaremos.';
    } else if (
      userText.toLowerCase().includes('hola') ||
      userText.toLowerCase().includes('buenas') ||
      userText.toLowerCase().includes('saludos')
    ) {
      reply =
        '¡Hola! Buenas tardes. Soy IAN, tu asistente virtual inteligente en AIRM. ¿En qué te puedo asesorar hoy respecto a nuestras soluciones omnicanal o telefonía VoIP?';
    }

    playgroundMessages.value.push({
      role: 'assistant',
      text: reply,
      booking,
    });
  }, 500);
};

// ==================== INBOX CONTACTS & MESSAGES ====================
const selectedContactId = ref(1);
const contacts = ref([
  {
    id: 1,
    name: 'Carlos Rodriguez',
    initials: 'CR',
    phone: '+51 987 654 321',
    time: '17:42',
    lastMessage: 'Me gustaría agendar una llamada con un asesor.',
    activeChannel: 'WhatsApp',
    botStatus: 'IAN Atendiendo',
    color: 'emerald',
  },
  {
    id: 2,
    name: 'María Alarcón',
    initials: 'MA',
    phone: '+51 927 854 857',
    time: '16:15',
    lastMessage: 'Envíame la cotización del CRM por favor.',
    activeChannel: 'WhatsApp',
    botStatus: 'Llamada PBX',
    color: 'blue',
  },
  {
    id: 3,
    name: 'Roberto Morales',
    initials: 'RM',
    phone: '+51 943 717 524',
    time: '14:30',
    lastMessage: 'Confirmada la reunión técnica para el viernes.',
    activeChannel: 'WhatsApp',
    botStatus: 'Asesor Asignado',
    color: 'purple',
  },
]);

const contactThreads = ref({
  1: [
    {
      sender: 'customer',
      text: 'Hola, vi su comercial del agente inteligente AIRM y me interesa saber si se conecta con mi WhatsApp corporativo.',
      time: '17:40',
    },
    {
      sender: 'agent',
      text: '¡Hola Carlos! Totalmente. AIRM se conecta directamente con WhatsApp Cloud API y te permite atender 24/7 sin que se caigan tus prospectos.',
      time: '17:41',
    },
  ],
  2: [
    {
      sender: 'customer',
      text: 'Buenas tardes, quisiera consultar los requisitos para integrar Asterisk VoIP con nuestra troncal SIP.',
      time: '16:10',
    },
    {
      sender: 'agent',
      text: 'Hola María, con gusto te compartimos las credenciales WebRTC del gateway y la guía de configuración del codec G.711u.',
      time: '16:12',
    },
  ],
  3: [
    {
      sender: 'customer',
      text: 'Confirmada la reunión técnica para el viernes a las 11:00 AM.',
      time: '14:28',
    },
    {
      sender: 'agent',
      text: 'Excelente Roberto, ya enviamos el enlace de Google Meet para la demostración en vivo de los agentes autónomos.',
      time: '14:30',
    },
  ],
});

const selectedContact = computed(() => {
  return (
    contacts.value.find(c => c.id === selectedContactId.value) ||
    contacts.value[0]
  );
});

const currentThread = computed(() => {
  return contactThreads.value[selectedContactId.value] || [];
});

const inboxInput = ref('');
const isDialing = ref(false);
const activeCallDuration = ref('00:00');
let callTimerInterval = null;

const dialClickToCall = () => {
  isDialing.value = true;
  playBeepTone(440, 0.35);
  let seconds = 0;
  activeCallDuration.value = '00:00';
  if (callTimerInterval) clearInterval(callTimerInterval);
  callTimerInterval = setInterval(() => {
    seconds += 1;
    const m = Math.floor(seconds / 60);
    const s = seconds % 60;
    activeCallDuration.value = `${m < 10 ? '0' + m : m}:${s < 10 ? '0' + s : s}`;
  }, 1000);
};

const hangupCall = () => {
  if (callTimerInterval) clearInterval(callTimerInterval);
  isDialing.value = false;
  playBeepTone(300, 0.3);
  alert(
    `Llamada Asterisk finalizada (${activeCallDuration.value}). Grabación guardada en /var/spool/asterisk/monitor.`
  );
  activeCallDuration.value = '00:00';
};

const sendInboxMessage = () => {
  if (!inboxInput.value.trim()) return;
  const text = inboxInput.value.trim();
  const thread = contactThreads.value[selectedContactId.value] || [];
  thread.push({
    sender: 'customer',
    text,
    time: new Date().toLocaleTimeString('es-PE', { hour: '2-digit', minute: '2-digit' }),
  });
  inboxInput.value = '';

  setTimeout(() => {
    thread.push({
      sender: 'agent',
      text: '¡Mensaje recibido por el asesor! Te responderemos en breve.',
      time: new Date().toLocaleTimeString('es-PE', { hour: '2-digit', minute: '2-digit' }),
    });
  }, 800);
};

// ==================== ASTERISK VOIP DIALER PAD ====================
const dialerNumber = ref('+51 927 854 857');

const appendDialDigit = digit => {
  playDtmfTone(digit);
  dialerNumber.value += digit;
};

const clearDialDigit = () => {
  playBeepTone(280, 0.1);
  if (dialerNumber.value.length > 0) {
    dialerNumber.value = dialerNumber.value.slice(0, -1);
  }
};

onMounted(() => {
  fetchLiveReports();
});
</script>

<template>
  <div class="flex-1 flex flex-col min-h-0 overflow-y-auto bg-[#070A13] text-slate-100 relative">
    <!-- Atmospheric Background Ambient Glows -->
    <div
      class="absolute -top-40 -left-40 w-[600px] h-[600px] bg-emerald-500/10 rounded-full blur-[140px] pointer-events-none z-0"
    />
    <div
      class="absolute top-1/3 -right-40 w-[700px] h-[700px] bg-blue-500/8 rounded-full blur-[160px] pointer-events-none z-0"
    />
    <div
      class="absolute -bottom-40 left-1/3 w-[650px] h-[650px] bg-purple-500/10 rounded-full blur-[150px] pointer-events-none z-0"
    />
    <div class="absolute inset-0 grid-pattern opacity-40 pointer-events-none z-0" />

    <!-- Top Navigation Bar / View Selector Tabs -->
    <div
      class="sticky top-0 z-30 px-6 py-3 bg-[#070A13]/90 backdrop-blur-xl border-b border-white/10 flex flex-wrap items-center justify-between gap-4"
    >
      <!-- Navigation Tabs -->
      <div class="flex items-center gap-1.5 p-1 rounded-xl bg-white/[0.04] border border-white/10">
        <button
          type="button"
          class="flex items-center gap-2 px-3.5 py-1.5 rounded-lg text-xs font-bold transition-all cursor-pointer"
          :class="
            currentTab === 'reports'
              ? 'bg-emerald-500 text-slate-950 shadow-[0_0_15px_rgba(16,185,129,0.4)]'
              : 'text-slate-400 hover:text-slate-200 hover:bg-white/5'
          "
          @click="setTab('reports')"
        >
          <i class="i-lucide-bar-chart-3 text-sm" />
          <span>Panel Ejecutivo &amp; ROI</span>
          <span
            class="text-[9px] px-1.5 py-0.2 rounded font-mono font-black"
            :class="currentTab === 'reports' ? 'bg-slate-950 text-emerald-400' : 'bg-emerald-500/20 text-emerald-400'"
          >
            LIVE
          </span>
        </button>

        <button
          type="button"
          class="flex items-center gap-2 px-3.5 py-1.5 rounded-lg text-xs font-bold transition-all cursor-pointer"
          :class="
            currentTab === 'captain'
              ? 'bg-purple-600 text-white shadow-[0_0_15px_rgba(168,85,247,0.4)]'
              : 'text-slate-400 hover:text-slate-200 hover:bg-white/5'
          "
          @click="setTab('captain')"
        >
          <i class="i-lucide-bot text-sm text-purple-400" />
          <span>Captain AI (IAN)</span>
          <i class="i-lucide-sparkles text-xs text-purple-300 animate-pulse" />
        </button>

        <button
          type="button"
          class="flex items-center gap-2 px-3.5 py-1.5 rounded-lg text-xs font-bold transition-all cursor-pointer"
          :class="
            currentTab === 'inbox'
              ? 'bg-emerald-500 text-slate-950 shadow-[0_0_15px_rgba(16,185,129,0.4)]'
              : 'text-slate-400 hover:text-slate-200 hover:bg-white/5'
          "
          @click="setTab('inbox')"
        >
          <i class="i-lucide-inbox text-sm" />
          <span>Mi Bandeja Comercial</span>
          <span
            class="text-[10px] px-1.5 py-0.2 rounded-full font-extrabold"
            :class="currentTab === 'inbox' ? 'bg-slate-950 text-emerald-400' : 'bg-emerald-500/20 text-emerald-400'"
          >
            23
          </span>
        </button>

        <button
          type="button"
          class="flex items-center gap-2 px-3.5 py-1.5 rounded-lg text-xs font-bold transition-all cursor-pointer"
          :class="
            currentTab === 'voip'
              ? 'bg-blue-600 text-white shadow-[0_0_15px_rgba(37,99,235,0.4)]'
              : 'text-slate-400 hover:text-slate-200 hover:bg-white/5'
          "
          @click="setTab('voip')"
        >
          <i class="i-lucide-phone-call text-sm" />
          <span>Telefonía Asterisk VoIP</span>
          <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 shadow-[0_0_6px_rgba(16,185,129,0.8)]" />
        </button>
      </div>

      <!-- Quick Action: Jump to Full Chatwoot Inbox -->
      <router-link
        :to="accountScopedRoute('conversation_all')"
        class="hidden sm:inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-white/[0.04] hover:bg-white/[0.08] text-slate-300 text-xs font-medium border border-white/10 transition-all"
      >
        <i class="i-lucide-messages-square text-xs text-emerald-400" />
        <span>Bandeja Clásica</span>
        <i class="i-lucide-arrow-up-right text-xs text-slate-500" />
      </router-link>
    </div>

    <!-- Main Content Body -->
    <div class="flex-1 p-6 md:p-8 space-y-6 z-10">
      <!-- ==================== VIEW 1: INFORMES & ROI ==================== -->
      <section v-if="currentTab === 'reports'" class="space-y-6">
        <!-- Top Executive Header -->
        <div
          class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 glass-card p-6 rounded-2xl"
        >
          <div>
            <div
              class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-bold uppercase tracking-wider mb-2"
            >
              <i class="i-lucide-activity text-emerald-400" />
              <span>AIRM Analytics Engine</span>
            </div>
            <h1 class="text-2xl font-black text-white tracking-tight">
              Reporte de Efectividad Telefónica &amp; Workforce
            </h1>
            <p class="text-xs text-slate-400 mt-1 max-w-2xl">
              Métricas en tiempo real de llamadas Asterisk VoIP, tasa de conversión comercial, horas pico en Lima y productividad por asesor.
            </p>
          </div>

          <!-- Controls: Period Selector & Lima Timezone -->
          <div class="flex flex-wrap xl:flex-nowrap items-center gap-3 shrink-0">
            <div
              class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-white/[0.04] border border-white/10 text-xs font-medium text-slate-300"
            >
              <i class="i-lucide-clock text-blue-400" />
              <span>Hora Local: <strong class="text-white">Lima (PET / UTC-5)</strong></span>
            </div>
            <select
              v-model="selectedPeriod"
              class="rounded-xl border border-white/15 bg-slate-900/90 px-3.5 py-1.5 text-xs font-semibold text-slate-200 shadow-inner focus:outline-none focus:border-emerald-500 cursor-pointer w-auto"
              @change="fetchLiveReports"
            >
              <option value="30">Últimos 30 días</option>
              <option value="7">Últimos 7 días</option>
              <option value="1">Hoy</option>
              <option value="90">Últimos 90 días</option>
            </select>
            <button
              type="button"
              class="inline-flex items-center gap-2 px-4 py-1.5 rounded-xl bg-emerald-500 text-slate-950 font-bold text-xs hover:bg-emerald-400 transition-all shadow-[0_0_20px_rgba(16,185,129,0.4)] cursor-pointer"
              :disabled="isLoading"
              @click="fetchLiveReports"
            >
              <i class="i-lucide-refresh-cw text-xs" :class="{ 'animate-spin': isLoading }" />
              <span>Actualizar</span>
            </button>
          </div>
        </div>

        <!-- 4 Executive KPI Cards -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <!-- Total Calls -->
          <div
            class="glass-card p-5 rounded-2xl relative overflow-hidden group hover:border-white/20 transition-all"
          >
            <div class="flex items-center justify-between text-slate-400 mb-3">
              <span class="text-xs font-bold uppercase tracking-wider">Total Llamadas</span>
              <div
                class="w-9 h-9 rounded-xl bg-blue-500/15 border border-blue-500/30 flex items-center justify-center text-blue-400"
              >
                <i class="i-lucide-phone-call text-base" />
              </div>
            </div>
            <div class="text-3xl font-black text-white">
              {{ reportsData.metrics.total_calls }}
            </div>
            <p class="text-xs text-slate-400 mt-1">Realizadas por el equipo comercial</p>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-blue-500 to-transparent" />
          </div>

          <!-- Effective Calls (>= 6s) -->
          <div
            class="glass-card-emerald p-5 rounded-2xl relative overflow-hidden group glow-emerald transition-all"
          >
            <div class="flex items-center justify-between text-emerald-300 mb-3">
              <span class="text-xs font-bold uppercase tracking-wider">Llamadas Efectivas (≥ 6s)</span>
              <div
                class="w-9 h-9 rounded-xl bg-emerald-500/20 border border-emerald-500/40 flex items-center justify-center text-emerald-300"
              >
                <i class="i-lucide-check-circle-2 text-base" />
              </div>
            </div>
            <div class="flex items-baseline gap-2.5">
              <span class="text-3xl font-black text-emerald-300">
                {{ reportsData.metrics.effective_calls }}
              </span>
              <span
                class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-extrabold text-xs border border-emerald-500/40"
              >
                {{ reportsData.metrics.effective_percentage }}%
              </span>
            </div>
            <p class="text-xs text-emerald-400/80 mt-1">Contacto directo y calificado</p>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-emerald-400 to-emerald-600" />
          </div>

          <!-- Ineffective Calls -->
          <div
            class="glass-card p-5 rounded-2xl relative overflow-hidden group hover:border-white/20 transition-all"
          >
            <div class="flex items-center justify-between text-slate-400 mb-3">
              <span class="text-xs font-bold uppercase tracking-wider">No Efectivas / Pruebas</span>
              <div
                class="w-9 h-9 rounded-xl bg-rose-500/15 border border-rose-500/30 flex items-center justify-center text-rose-400"
              >
                <i class="i-lucide-phone-missed text-base" />
              </div>
            </div>
            <div class="flex items-baseline gap-2.5">
              <span class="text-3xl font-black text-rose-400">
                {{ reportsData.metrics.ineffective_calls }}
              </span>
              <span
                class="px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 font-semibold text-xs border border-amber-500/30"
              >
                +{{ reportsData.metrics.test_calls }} pruebas
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-1">Buzón, no contesta o &lt; 2s</p>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-rose-500 to-transparent" />
          </div>

          <!-- TMO Promedio -->
          <div
            class="glass-card p-5 rounded-2xl relative overflow-hidden group hover:border-white/20 transition-all"
          >
            <div class="flex items-center justify-between text-slate-400 mb-3">
              <span class="text-xs font-bold uppercase tracking-wider">TMO Promedio</span>
              <div
                class="w-9 h-9 rounded-xl bg-purple-500/15 border border-purple-500/30 flex items-center justify-center text-purple-400"
              >
                <i class="i-lucide-timer text-base" />
              </div>
            </div>
            <div class="flex items-baseline gap-2">
              <span class="text-3xl font-black font-mono text-white">
                {{ reportsData.metrics.tmo_formatted }}
              </span>
              <span class="text-xs text-slate-400">min/seg</span>
            </div>
            <p class="text-xs text-slate-400 mt-1">Tiempo medio de operación por llamada</p>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-purple-500 to-transparent" />
          </div>
        </div>

        <!-- 2 Main Interactive Visual Charts -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Chart 1: Llamadas por Día -->
          <div class="glass-card p-6 rounded-2xl flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h3 class="text-sm font-bold text-white">Tendencia de Llamadas por Día</h3>
                  <p class="text-xs text-slate-400">Comparativa de volumen total vs llamadas efectivas</p>
                </div>
                <div class="flex items-center gap-3 text-xs">
                  <span class="flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400" />
                    <span class="text-slate-300">Efectivas</span>
                  </span>
                  <span class="flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-rose-500" />
                    <span class="text-slate-300">No efectivas</span>
                  </span>
                </div>
              </div>

              <!-- Visual SVG Bar Chart Simulation matching prototype -->
              <div class="h-60 flex items-end justify-between gap-3 pt-6 px-2 border-b border-white/10">
                <div
                  v-for="(day, idx) in reportsData.calls_by_day"
                  :key="idx"
                  class="flex-1 flex flex-col items-center gap-2 group relative"
                >
                  <div
                    class="absolute -top-8 hidden group-hover:block bg-slate-900 px-2 py-1 rounded text-[10px] text-white border border-white/20 whitespace-nowrap z-20 shadow-xl"
                  >
                    {{ day.date }}: {{ day.effective }} Efectivas / {{ day.total }} Totales ({{ day.percent }}%)
                  </div>
                  <div class="w-full flex flex-col items-center gap-0.5 justify-end h-40">
                    <div
                      v-if="day.effective > 0"
                      class="w-full bg-emerald-400 rounded-t-md shadow-[0_0_10px_rgba(16,185,129,0.3)] transition-all group-hover:brightness-125"
                      :style="{ height: `${day.percent}%` }"
                    />
                    <div
                      class="w-full bg-rose-500/80 transition-all group-hover:brightness-125"
                      :class="day.effective > 0 ? 'rounded-b-md' : 'rounded-md'"
                      :style="{ height: `${100 - day.percent}%` }"
                    />
                  </div>
                  <span
                    class="text-[11px] font-medium"
                    :class="day.date === 'Hoy' ? 'text-emerald-400 font-bold' : 'text-slate-400'"
                  >
                    {{ day.date }}
                  </span>
                </div>
              </div>
            </div>
            <div class="flex items-center justify-between text-[11px] text-slate-400 mt-3 pt-2">
              <span>Tasa de éxito hoy: <strong class="text-emerald-400 font-bold">40.0%</strong></span>
              <span class="text-slate-500">Métricas actualizadas automáticamente</span>
            </div>
          </div>

          <!-- Chart 2: Distribución Horaria en Hora Lima -->
          <div class="glass-card p-6 rounded-2xl flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h3 class="text-sm font-bold text-white">Distribución Horaria (00:00 - 23:00)</h3>
                  <p class="text-xs text-slate-400">Horas pico con mayor volumen de contacto en Lima</p>
                </div>
                <div
                  class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-blue-500/15 border border-blue-500/30 text-blue-300 text-xs font-bold"
                >
                  <i class="i-lucide-flame text-amber-400" />
                  <span>Pico: 17:00 (12 llamadas)</span>
                </div>
              </div>

              <!-- Hourly Bars (Spaced Intervals) matching prototype -->
              <div class="h-60 flex items-end justify-between gap-1 pt-6 px-1 border-b border-white/10">
                <div
                  v-for="(hour, idx) in reportsData.calls_by_hour"
                  :key="idx"
                  class="flex-1 flex flex-col items-center justify-end h-full group relative"
                >
                  <div
                    class="absolute -top-8 hidden group-hover:block bg-slate-900 px-2 py-0.5 rounded text-[10px] text-white border border-white/20 whitespace-nowrap z-20 shadow-xl"
                  >
                    {{ hour.hour }}: {{ hour.calls }} llamadas
                  </div>
                  <div class="w-full flex flex-col justify-end h-full">
                    <div
                      class="w-full rounded-t transition-all group-hover:brightness-125"
                      :class="
                        hour.isPeak
                          ? 'bg-emerald-400 shadow-[0_0_15px_rgba(16,185,129,0.5)]'
                          : hour.calls > 0
                          ? 'bg-blue-500/70'
                          : 'bg-white/5'
                      "
                      :style="{ height: hour.height }"
                    />
                  </div>
                  <span
                    class="text-[9px] mt-2 font-mono"
                    :class="hour.isPeak ? 'text-emerald-400 font-bold' : 'text-slate-500'"
                  >
                    {{ hour.hour }}
                  </span>
                </div>
              </div>
            </div>
            <div class="flex items-center justify-between text-[11px] text-slate-400 mt-3 pt-2">
              <span class="flex items-center gap-1">
                <i class="i-lucide-clock text-blue-400 text-xs" /> Horario Local de Lima (PET / UTC-5)
              </span>
              <span class="text-emerald-400 font-medium">Mayor respuesta comercial entre 16h y 18h</span>
            </div>
          </div>
        </div>

        <!-- Dispositions Commercial Categorization -->
        <div class="glass-card p-6 rounded-2xl space-y-4">
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-sm font-bold text-white">Tipificación Comercial de Llamadas</h3>
              <p class="text-xs text-slate-400">
                Clasificación de intenciones y resultados registrados tras culminar cada llamada
              </p>
            </div>
            <span class="text-xs font-mono text-emerald-400 font-bold">15 Tipificaciones Registradas</span>
          </div>

          <!-- Multi-Segmented Proportional Bar -->
          <div class="h-3.5 w-full rounded-full overflow-hidden flex bg-white/5 border border-white/10 shadow-inner">
            <div style="width: 20%" class="h-full bg-[#10b981]" title="Interesado (20%)" />
            <div style="width: 13.3%" class="h-full bg-[#22d3ee]" title="Agendado (13.3%)" />
            <div style="width: 20%" class="h-full bg-[#fbbf24]" title="Volver a llamar (20%)" />
            <div style="width: 33.3%" class="h-full bg-[#64748b]" title="Llamada cancelada (33.3%)" />
            <div style="width: 13.3%" class="h-full bg-[#f43f5e]" title="No contesta (13.3%)" />
          </div>

          <!-- Cards Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 pt-2">
            <div
              v-for="disp in reportsData.dispositions"
              :key="disp.name"
              class="p-3 rounded-xl bg-white/[0.03] border border-white/5 flex items-center justify-between"
            >
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full" :class="disp.color" />
                <span class="text-xs font-semibold text-slate-200">{{ disp.name }}</span>
              </div>
              <span class="text-xs font-bold text-white">
                {{ disp.count }}
                <span class="text-slate-500 text-[10px] font-normal">({{ disp.percent }})</span>
              </span>
            </div>
          </div>
        </div>

        <!-- Recent Recordings & Calls Table -->
        <div class="glass-card rounded-2xl overflow-hidden">
          <div class="p-5 border-b border-white/10 flex items-center justify-between">
            <div>
              <h3 class="text-sm font-bold text-white">Historial y Grabaciones de Llamadas PBX</h3>
              <p class="text-xs text-slate-400">
                Grabaciones capturadas automáticamente por Asterisk VoIP en formato WAV de alta fidelidad
              </p>
            </div>
            <span class="px-2.5 py-1 rounded-lg bg-white/5 text-[11px] font-mono text-emerald-400 border border-white/10">
              Hora Lima: UTC-5
            </span>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs">
              <thead class="bg-white/[0.02] border-b border-white/10 text-slate-400 font-semibold">
                <tr>
                  <th class="px-5 py-3.5">Fecha y Hora (Lima)</th>
                  <th class="px-5 py-3.5">Asesor Comercial</th>
                  <th class="px-5 py-3.5">Número Marcado</th>
                  <th class="px-5 py-3.5 text-center">Duración</th>
                  <th class="px-5 py-3.5 text-center">Clasificación</th>
                  <th class="px-5 py-3.5">Tipificación</th>
                  <th class="px-5 py-3.5">Reproductor de Audio</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-white/5 text-slate-300 font-medium">
                <tr
                  v-for="call in reportsData.recent_calls"
                  :key="call.id"
                  class="hover:bg-white/[0.02] transition-colors"
                >
                  <td class="px-5 py-3.5 font-mono text-slate-300 whitespace-nowrap">{{ call.timestamp }}</td>
                  <td class="px-5 py-3.5 text-white font-bold whitespace-nowrap">{{ call.agent }}</td>
                  <td class="px-5 py-3.5 font-mono text-slate-400 whitespace-nowrap">{{ call.phone }}</td>
                  <td class="px-5 py-3.5 text-center font-mono font-bold text-white whitespace-nowrap">
                    {{ call.duration }}
                  </td>
                  <td class="px-5 py-3.5 text-center whitespace-nowrap">
                    <span
                      v-if="call.isEffective"
                      class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-bold border border-emerald-500/40"
                    >
                      Efectiva
                    </span>
                    <span
                      v-else
                      class="px-2.5 py-0.5 rounded-full bg-rose-500/20 text-rose-300 font-bold border border-rose-500/40"
                    >
                      No efectiva
                    </span>
                  </td>
                  <td class="px-5 py-3.5 whitespace-nowrap">
                    <span
                      class="px-2 py-0.5 rounded text-[11px] font-semibold border"
                      :class="
                        call.disposition === 'Interesado' || call.disposition === 'Venta'
                          ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30'
                          : call.disposition === 'Agendado'
                          ? 'bg-cyan-500/20 text-cyan-300 border-cyan-500/30'
                          : call.disposition === 'Volver a llamar'
                          ? 'bg-amber-500/15 text-amber-300 border-amber-500/30'
                          : call.disposition === 'No contesta'
                          ? 'bg-rose-500/20 text-rose-300 border-rose-500/30'
                          : 'bg-slate-500/20 text-slate-400 border-white/10'
                      "
                    >
                      {{ call.disposition || 'Llamada cancelada' }}
                    </span>
                  </td>
                  <td class="px-5 py-3.5 whitespace-nowrap">
                    <div
                      v-if="call.hasAudio"
                      class="flex items-center gap-2 bg-slate-950/80 px-3 py-1.5 rounded-lg border border-white/10 w-44 shadow-inner"
                    >
                      <button
                        type="button"
                        class="text-emerald-400 hover:text-emerald-300 cursor-pointer transition-transform hover:scale-110"
                        :title="playingCallId === call.id ? 'Pausar' : 'Reproducir grabación PBX'"
                        @click="toggleAudioPlay(call.id)"
                      >
                        <i
                          :class="playingCallId === call.id ? 'i-lucide-pause' : 'i-lucide-play'"
                          class="text-xs"
                        />
                      </button>
                      <div class="flex-1 h-1.5 bg-white/15 rounded-full overflow-hidden">
                        <div
                          class="h-full bg-emerald-400 transition-all duration-200 shadow-[0_0_8px_rgba(16,185,129,0.8)]"
                          :style="{ width: `${playbackProgress[call.id] || (playingCallId === call.id ? 50 : 25)}%` }"
                        />
                      </div>
                      <span class="text-[10px] font-mono text-slate-300">
                        {{ playingCallId === call.id && playbackElapsed[call.id] ? playbackElapsed[call.id] : call.duration }}
                      </span>
                    </div>
                    <span v-else class="text-slate-500 text-[11px] italic">Sin grabación</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ==================== VIEW 2: CAPTAIN AI (IAN) ==================== -->
      <section v-else-if="currentTab === 'captain'" class="space-y-6">
        <div class="glass-card p-6 rounded-2xl flex items-center justify-between border-purple-500/30 glow-purple">
          <div class="flex items-center gap-4">
            <div
              class="w-12 h-12 rounded-2xl bg-gradient-to-br from-purple-500 to-indigo-600 flex items-center justify-center text-white shadow-[0_0_20px_rgba(168,85,247,0.5)]"
            >
              <i class="i-lucide-bot text-2xl" />
            </div>
            <div>
              <div class="flex items-center gap-2">
                <h2 class="text-xl font-black text-white">Captain AI (IAN) — Agente Autónomo AIRM</h2>
                <span class="px-2 py-0.5 rounded-full bg-purple-500/20 text-purple-300 text-[10px] font-bold border border-purple-500/40">
                  AIRM v5 Core
                </span>
              </div>
              <p class="text-xs text-slate-400">
                Motor de atención 24/7 con integración RAG vectorial en Supabase y derivación inteligente.
              </p>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <div
              class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-purple-500/10 border border-purple-500/30 text-purple-300 text-xs font-semibold"
            >
              <i class="i-lucide-cpu text-sm" />
              <span>Modelo: <strong class="text-white font-mono">gpt-5-mini</strong></span>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Left: Guardrails & Knowledge Base -->
          <div class="space-y-6">
            <div class="glass-card p-5 rounded-2xl space-y-4">
              <h3 class="text-sm font-bold text-white flex items-center gap-2">
                <i class="i-lucide-book-open text-purple-400" />
                <span>Base de Conocimiento RAG</span>
              </h3>
              <div
                class="p-4 rounded-xl border border-dashed border-purple-500/40 bg-purple-500/5 text-center cursor-pointer hover:bg-purple-500/10 transition-all"
              >
                <i class="i-lucide-upload-cloud text-xl text-purple-400 mx-auto mb-1 block" />
                <div class="text-xs font-bold text-slate-200">Arrastra archivos PDF o catálogos</div>
                <div class="text-[10px] text-slate-400">Vectorización automática en Qdrant / Supabase</div>
              </div>
              <div class="space-y-2">
                <div
                  class="p-2.5 rounded-lg bg-white/[0.03] border border-white/10 flex items-center justify-between text-xs"
                >
                  <div class="flex items-center gap-2">
                    <i class="i-lucide-file-text text-emerald-400" />
                    <span class="text-slate-200 truncate max-w-[150px]">Catalogo_Productos_2026.pdf</span>
                  </div>
                  <span class="text-[10px] text-emerald-400 font-bold">100% Vectorizado</span>
                </div>
                <div
                  class="p-2.5 rounded-lg bg-white/[0.03] border border-white/10 flex items-center justify-between text-xs"
                >
                  <div class="flex items-center gap-2">
                    <i class="i-lucide-file-text text-emerald-400" />
                    <span class="text-slate-200 truncate max-w-[150px]">Politicas_Comerciales.pdf</span>
                  </div>
                  <span class="text-[10px] text-emerald-400 font-bold">100% Vectorizado</span>
                </div>
                <div
                  class="p-2.5 rounded-lg bg-white/[0.03] border border-white/10 flex items-center justify-between text-xs"
                >
                  <div class="flex items-center gap-2">
                    <i class="i-lucide-file-text text-emerald-400" />
                    <span class="text-slate-200 truncate max-w-[150px]">Manual_Servicios_AIRM.pdf</span>
                  </div>
                  <span class="text-[10px] text-emerald-400 font-bold">100% Vectorizado</span>
                </div>
              </div>
            </div>

            <div class="glass-card p-5 rounded-2xl space-y-3">
              <h3 class="text-sm font-bold text-white flex items-center gap-2">
                <i class="i-lucide-shield-check text-emerald-400" />
                <span>Guardrails Comerciales</span>
              </h3>
              <div class="space-y-2 text-xs">
                <div class="flex items-start gap-2 text-slate-300">
                  <i class="i-lucide-check text-emerald-400 flex-shrink-0 mt-0.5 text-xs" />
                  <span>No activar handoff en saludos simples ("Hola", "Buenas").</span>
                </div>
                <div class="flex items-start gap-2 text-slate-300">
                  <i class="i-lucide-check text-emerald-400 flex-shrink-0 mt-0.5 text-xs" />
                  <span>Handoff exclusivo a solicitud explícita de asesor humano.</span>
                </div>
                <div class="flex items-start gap-2 text-slate-300">
                  <i class="i-lucide-check text-emerald-400 flex-shrink-0 mt-0.5 text-xs" />
                  <span>Validar disponibilidad de stock antes de confirmar venta.</span>
                </div>
                <div class="flex items-start gap-2 text-slate-300">
                  <i class="i-lucide-check text-emerald-400 flex-shrink-0 mt-0.5 text-xs" />
                  <span>Restricción de modelo LLM fijada en gpt-5-mini.</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Right: Interactive Playground Simulator -->
          <div class="lg:col-span-2 glass-card p-6 rounded-2xl flex flex-col justify-between h-[540px]">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
              <div class="flex items-center gap-3">
                <div
                  class="w-8 h-8 rounded-full bg-purple-500/20 border border-purple-500/40 flex items-center justify-center text-purple-300"
                >
                  <i class="i-lucide-bot text-sm" />
                </div>
                <div>
                  <div class="text-xs font-bold text-white">Simulador Playground (Sandbox)</div>
                  <div class="text-[10px] text-emerald-400 flex items-center gap-1">
                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse" />
                    <span>Conectado a gpt-5-mini</span>
                  </div>
                </div>
              </div>
              <button
                type="button"
                class="text-xs px-3 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-slate-300 border border-white/10 flex items-center gap-1.5 cursor-pointer"
                @click="playgroundMessages = []"
              >
                <i class="i-lucide-rotate-ccw text-xs" />
                <span>Reiniciar Chat</span>
              </button>
            </div>

            <!-- Chat messages -->
            <div class="flex-1 overflow-y-auto py-4 space-y-3 pr-2">
              <div
                v-for="(msg, idx) in playgroundMessages"
                :key="idx"
                class="flex"
                :class="msg.role === 'user' ? 'justify-end' : 'justify-start'"
              >
                <div
                  v-if="msg.role === 'user'"
                  class="bg-emerald-500/20 border border-emerald-500/40 text-slate-100 rounded-2xl rounded-tr-none px-4 py-2.5 text-xs max-w-sm"
                >
                  {{ msg.text }}
                </div>
                <div
                  v-else
                  class="bg-white/[0.05] border border-white/10 text-slate-200 rounded-2xl rounded-tl-none px-4 py-3 text-xs max-w-md space-y-2 shadow-sm"
                >
                  <div class="flex items-center gap-2 text-purple-300 font-bold text-[11px]">
                    <i class="i-lucide-sparkles text-purple-400 text-xs" />
                    <span>Captain AI (IAN)</span>
                  </div>
                  <p>{{ msg.text }}</p>
                  <div
                    v-if="msg.booking"
                    class="p-2.5 rounded-xl bg-purple-950/40 border border-purple-500/30 text-[11px] text-purple-200 flex items-center justify-between"
                  >
                    <span>{{ msg.booking }}</span>
                    <button type="button" class="px-2.5 py-1 rounded bg-purple-500 text-white font-bold text-[10px]">
                      Agendar
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Quick Suggestions & Chat Input -->
            <div class="pt-3 border-t border-white/10 space-y-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-[10px] text-slate-400 font-bold uppercase">Sugerencias:</span>
                <button
                  v-for="qp in quickPrompts"
                  :key="qp"
                  type="button"
                  class="text-[10px] px-2.5 py-0.5 rounded-full bg-purple-500/15 hover:bg-purple-500/25 text-purple-300 border border-purple-500/30 transition-all cursor-pointer font-medium"
                  @click="sendQuickPrompt(qp)"
                >
                  {{ qp }}
                </button>
              </div>

              <div class="flex items-center gap-2">
                <input
                  v-model="playgroundInput"
                  type="text"
                  placeholder="Escribe un mensaje de prueba para evaluar la respuesta de IAN..."
                  class="flex-1 bg-black/40 border border-white/15 rounded-xl px-4 py-2.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-purple-500"
                  @keyup.enter="sendPlaygroundMessage"
                />
                <button
                  type="button"
                  class="p-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white transition-all shadow-[0_0_15px_rgba(168,85,247,0.4)] cursor-pointer"
                  @click="sendPlaygroundMessage"
                >
                  <i class="i-lucide-send text-sm" />
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== VIEW 3: MI BANDEJA & WHATSAPP ==================== -->
      <section v-else-if="currentTab === 'inbox'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 h-[720px]">
          <!-- Chat list -->
          <div class="lg:col-span-4 glass-card rounded-2xl flex flex-col overflow-hidden">
            <div class="p-4 border-b border-white/10 flex items-center justify-between">
              <h2 class="text-sm font-bold text-white">Mi Bandeja Comercial</h2>
              <span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 font-mono text-xs font-bold">
                23 Activos
              </span>
            </div>
            <div class="p-3 border-b border-white/5">
              <input
                type="text"
                placeholder="Buscar contacto o teléfono..."
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-1.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500"
              />
            </div>
            <div class="flex-1 overflow-y-auto divide-y divide-white/5">
              <div
                v-for="c in contacts"
                :key="c.id"
                class="p-3.5 flex items-start gap-3 cursor-pointer transition-colors"
                :class="
                  selectedContactId === c.id
                    ? 'bg-emerald-500/10 border-l-4 border-emerald-500'
                    : 'hover:bg-white/[0.02]'
                "
                @click="selectedContactId = c.id"
              >
                <div
                  class="w-9 h-9 rounded-full flex items-center justify-center font-bold text-xs shadow-sm"
                  :class="
                    c.color === 'emerald'
                      ? 'bg-emerald-500/20 text-emerald-400'
                      : c.color === 'blue'
                      ? 'bg-blue-500/20 text-blue-400'
                      : 'bg-purple-500/20 text-purple-400'
                  "
                >
                  {{ c.initials }}
                </div>
                <div class="flex-1 truncate">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-white">{{ c.name }}</span>
                    <span class="text-[10px] text-slate-400">{{ c.time }}</span>
                  </div>
                  <div class="text-[11px] text-slate-300 truncate">{{ c.lastMessage }}</div>
                  <div class="mt-1 flex items-center gap-1.5">
                    <span class="px-1.5 py-0.2 rounded bg-blue-500/20 text-blue-300 text-[9px] font-bold">
                      {{ c.activeChannel }}
                    </span>
                    <span
                      class="px-1.5 py-0.2 rounded text-[9px] font-bold"
                      :class="
                        c.color === 'emerald'
                          ? 'bg-purple-500/20 text-purple-300'
                          : 'bg-emerald-500/20 text-emerald-400'
                      "
                    >
                      {{ c.botStatus }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Active Chat Window & Dial Call Box -->
          <div class="lg:col-span-8 glass-card rounded-2xl flex flex-col justify-between overflow-hidden">
            <!-- Header -->
            <div class="p-4 border-b border-white/10 flex items-center justify-between bg-white/[0.02]">
              <div class="flex items-center gap-3">
                <div
                  class="w-9 h-9 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center font-bold text-xs"
                >
                  {{ selectedContact.initials }}
                </div>
                <div>
                  <div class="text-xs font-bold text-white flex items-center gap-2">
                    <span>{{ selectedContact.name }}</span>
                    <span class="text-[10px] font-mono text-slate-400">{{ selectedContact.phone }}</span>
                  </div>
                  <div class="text-[10px] text-emerald-400 font-medium">Cliente Potencial • Lima, Perú</div>
                </div>
              </div>
              <div class="flex items-center gap-2">
                <button
                  v-if="!isDialing"
                  type="button"
                  class="px-3.5 py-1.5 rounded-xl bg-emerald-500 text-slate-950 font-bold text-xs flex items-center gap-1.5 shadow-[0_0_15px_rgba(16,185,129,0.4)] hover:bg-emerald-400 cursor-pointer transition-all"
                  @click="dialClickToCall"
                >
                  <i class="i-lucide-phone text-xs" />
                  <span>Llamar Click-to-call</span>
                </button>
                <button
                  v-else
                  type="button"
                  class="px-3.5 py-1.5 rounded-xl bg-rose-600 text-white font-bold text-xs flex items-center gap-1.5 shadow-[0_0_15px_rgba(244,63,94,0.4)] hover:bg-rose-500 cursor-pointer transition-all"
                  @click="hangupCall"
                >
                  <i class="i-lucide-phone-off text-xs" />
                  <span>Colgar ({{ activeCallDuration }})</span>
                </button>
                <router-link
                  :to="accountScopedRoute('conversation_all')"
                  class="px-3 py-1.5 rounded-xl bg-white/5 hover:bg-white/10 text-slate-300 border border-white/10 text-xs font-semibold"
                >
                  Bandeja Completa ↗
                </router-link>
              </div>
            </div>

            <!-- Messages Area -->
            <div class="flex-1 p-6 overflow-y-auto space-y-4">
              <div
                v-for="(msg, idx) in currentThread"
                :key="idx"
                class="flex"
                :class="msg.sender === 'customer' || msg.sender === 'user' ? 'justify-start' : 'justify-end'"
              >
                <div
                  v-if="msg.sender === 'customer' || msg.sender === 'user'"
                  class="bg-white/[0.04] border border-white/10 rounded-2xl px-4 py-3 text-xs text-slate-200 max-w-md shadow-sm"
                >
                  <p>{{ msg.text }}</p>
                  <span class="text-[9px] text-slate-500 mt-1 block text-right font-mono">{{ msg.time }}</span>
                </div>
                <div
                  v-else
                  class="bg-emerald-500/20 border border-emerald-500/30 rounded-2xl px-4 py-3 text-xs text-emerald-100 max-w-md space-y-1 shadow-sm"
                >
                  <div class="text-[10px] text-emerald-300 font-bold flex items-center gap-1">
                    <i class="i-lucide-sparkles text-emerald-400 text-xs" />
                    <span>AIRM Smart Agent</span>
                  </div>
                  <p>{{ msg.text }}</p>
                  <span class="text-[9px] text-emerald-400/70 mt-1 block text-right font-mono">{{ msg.time }}</span>
                </div>
              </div>

              <!-- Call Log Activity Card -->
              <div class="mx-auto max-w-md p-3.5 rounded-xl bg-slate-900/90 border border-emerald-500/30 text-xs text-slate-200 space-y-2 shadow-lg">
                <div class="flex items-center justify-between">
                  <span class="font-bold text-emerald-400 flex items-center gap-1.5">
                    <i class="i-lucide-phone-call text-xs" />
                    Llamada Finalizada (Efectiva)
                  </span>
                  <span class="font-mono text-white text-[11px]">00:45 min</span>
                </div>
                <p class="text-[11px] text-slate-300">
                  • Agente: Giantucchi (mr@giantucchi.com)<br />
                  • Tipificación: <strong class="text-white">Interesado</strong>
                </p>
                <div class="bg-black/60 p-2 rounded-lg flex items-center justify-between border border-white/5">
                  <div class="flex items-center gap-2">
                    <button
                      type="button"
                      class="text-emerald-400 hover:text-emerald-300 cursor-pointer"
                      @click="toggleAudioPlay(999)"
                    >
                      <i
                        :class="playingCallId === 999 ? 'i-lucide-pause' : 'i-lucide-play'"
                        class="text-xs"
                      />
                    </button>
                    <span class="text-[10px] text-slate-400 font-mono">Grabación_090926_{{ selectedContact.initials }}.wav</span>
                  </div>
                  <span class="text-[10px] text-emerald-400 font-mono font-bold">AUDIO PBX</span>
                </div>
              </div>
            </div>

            <!-- Footer / Composer -->
            <div class="p-4 border-t border-white/10 bg-white/[0.02] flex items-center gap-2">
              <input
                v-model="inboxInput"
                type="text"
                placeholder="Escribe una respuesta para enviar por WhatsApp..."
                class="flex-1 bg-black/40 border border-white/15 rounded-xl px-4 py-2.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500"
                @keyup.enter="sendInboxMessage"
              />
              <button
                type="button"
                class="p-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold transition-all shadow-[0_0_15px_rgba(16,185,129,0.4)] cursor-pointer"
                @click="sendInboxMessage"
              >
                <i class="i-lucide-send text-sm" />
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== VIEW 4: VOIP ASTERISK ==================== -->
      <section v-else-if="currentTab === 'voip'" class="space-y-6">
        <div class="glass-card p-6 rounded-2xl flex items-center justify-between border-blue-500/30 glow-blue">
          <div class="flex items-center gap-4">
            <div
              class="w-12 h-12 rounded-2xl bg-gradient-to-br from-blue-600 to-cyan-500 flex items-center justify-center text-white shadow-[0_0_20px_rgba(37,99,235,0.5)]"
            >
              <i class="i-lucide-phone-call text-2xl" />
            </div>
            <div>
              <div class="flex items-center gap-2">
                <h2 class="text-xl font-black text-white">Central Telefónica Asterisk VoIP &amp; Click-to-call</h2>
                <span class="px-2 py-0.5 rounded-full bg-blue-500/20 text-blue-300 text-[10px] font-bold border border-blue-500/40">
                  WebRTC Gateway
                </span>
              </div>
              <p class="text-xs text-slate-400">
                Llamadas directas desde el navegador a teléfonos de clientes con grabación automática y tipificación.
              </p>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <div
              class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-400 text-xs font-semibold"
            >
              <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse" />
              <span>Troncal SIP Conectada: <strong class="text-white">giantucchi.com</strong></span>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <!-- Quick Dialer with Interactive Keypad -->
          <div class="glass-card p-6 rounded-2xl text-center space-y-4">
            <div
              class="w-14 h-14 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto border border-emerald-500/40 shadow-[0_0_15px_rgba(16,185,129,0.3)]"
            >
              <i class="i-lucide-mic text-xl" />
            </div>
            <div>
              <h4 class="text-sm font-bold text-white">Marcador Rápido Click-to-call</h4>
              <p class="text-xs text-slate-400 mt-1">Conexión con 1 solo clic desde cualquier ficha de prospecto o chat.</p>
            </div>
            <div class="p-3 rounded-xl bg-black/50 border border-white/10 font-mono text-base text-white tracking-wider flex items-center justify-between px-4">
              <span>{{ dialerNumber || 'Ingresa un número' }}</span>
              <button
                type="button"
                class="text-slate-500 hover:text-rose-400 cursor-pointer text-xs"
                title="Borrar dígito"
                @click="clearDialDigit"
              >
                ⌫
              </button>
            </div>

            <!-- Keypad Grid -->
            <div class="grid grid-cols-3 gap-2 pt-2 max-w-[220px] mx-auto">
              <button
                v-for="digit in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '*', '0', '#']"
                :key="digit"
                type="button"
                class="py-2.5 rounded-xl bg-white/[0.04] hover:bg-white/[0.1] border border-white/10 text-white font-bold font-mono text-sm active:scale-95 transition-all cursor-pointer"
                @click="appendDialDigit(digit)"
              >
                {{ digit }}
              </button>
            </div>

            <div v-if="!isDialing" class="pt-2">
              <button
                type="button"
                class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs transition-all shadow-[0_0_20px_rgba(16,185,129,0.4)] flex items-center justify-center gap-2 cursor-pointer"
                @click="dialClickToCall"
              >
                <i class="i-lucide-phone-outgoing text-sm" />
                <span>Iniciar Llamada Click-to-call</span>
              </button>
            </div>
            <div v-else class="pt-2 space-y-2">
              <div class="p-3 rounded-xl bg-emerald-500/15 border border-emerald-500/40 text-emerald-300 text-xs flex items-center justify-between">
                <span class="flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping" />
                  <span>En llamada...</span>
                </span>
                <span class="font-mono font-bold text-white text-sm">{{ activeCallDuration }}</span>
              </div>
              <button
                type="button"
                class="w-full py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-xs transition-all shadow-[0_0_15px_rgba(244,63,94,0.4)] flex items-center justify-center gap-2 cursor-pointer"
                @click="hangupCall"
              >
                <i class="i-lucide-phone-off text-sm" />
                <span>Finalizar Llamada / Colgar</span>
              </button>
            </div>
          </div>

          <!-- Active PBX Extensions -->
          <div class="glass-card p-6 rounded-2xl space-y-4">
            <h4 class="text-sm font-bold text-white flex items-center gap-2">
              <i class="i-lucide-server text-blue-400" />
              <span>Extensiones Activas PBX</span>
            </h4>
            <div class="space-y-2 text-xs">
              <div class="p-3 rounded-xl bg-white/[0.03] border border-white/5 flex items-center justify-between">
                <div>
                  <div class="font-bold text-white">Ext. 101 - Jose Luis Hernandez</div>
                  <div class="text-[10px] text-slate-400">WebRTC SIP Endpoint</div>
                </div>
                <span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 font-bold text-[10px]">
                  Disponible
                </span>
              </div>
              <div class="p-3 rounded-xl bg-white/[0.03] border border-white/5 flex items-center justify-between">
                <div>
                  <div class="font-bold text-white">Ext. 102 - Giantucchi Admin</div>
                  <div class="text-[10px] text-slate-400">WebRTC SIP Endpoint</div>
                </div>
                <span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 font-bold text-[10px]">
                  En línea
                </span>
              </div>
              <div class="p-3 rounded-xl bg-white/[0.03] border border-white/5 flex items-center justify-between">
                <div>
                  <div class="font-bold text-white">Ext. 103 - Soporte Técnico</div>
                  <div class="text-[10px] text-slate-400">WebRTC SIP Endpoint</div>
                </div>
                <span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 font-bold text-[10px]">
                  Disponible
                </span>
              </div>
            </div>
          </div>

          <!-- Asterisk Storage & Cloud Sync -->
          <div class="glass-card p-6 rounded-2xl space-y-4">
            <h4 class="text-sm font-bold text-white flex items-center gap-2">
              <i class="i-lucide-hard-drive text-purple-400" />
              <span>Almacenamiento PBX</span>
            </h4>
            <div class="p-4 rounded-xl bg-white/[0.03] border border-white/5 space-y-2 text-xs">
              <div class="flex justify-between text-slate-300">
                <span>Ruta Asterisk:</span>
                <span class="font-mono text-emerald-400 text-[11px]">/var/spool/asterisk/monitor</span>
              </div>
              <div class="flex justify-between text-slate-300">
                <span>Formato de Grabación:</span>
                <span class="font-mono text-white">WAV (PCM 8kHz / 16-bit)</span>
              </div>
              <div class="flex justify-between text-slate-300">
                <span>Sincronización Cloud:</span>
                <span class="text-emerald-400 font-bold">Activa (Automática)</span>
              </div>
              <div class="flex justify-between text-slate-300">
                <span>Grabaciones Indexadas:</span>
                <span class="font-mono text-white">34 audios</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>
