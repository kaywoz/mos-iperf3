<template>
  <div>
    <h2 class="mb-4">{{ $t('plugin_iperf3.title') }}</h2>

    <v-skeleton-loader v-if="loading" :loading="true" type="card" />

    <div v-else style="margin-bottom: 80px">
      <!-- Version Info -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-information-outline</v-icon>
          <span>{{ version }}</span>
        </v-card-title>
      </v-card>

      <!-- Server Section -->
      <v-container fluid class="pt-2 pr-0 pl-0 pb-2">
        <div class="d-flex align-center ga-3 mb-4">
          <div style="width: 4px; height: 32px; border-radius: 2px; background: rgb(var(--v-theme-primary))"></div>
          <h2 class="font-weight-medium ma-0" style="font-weight: 600; line-height: 1.1">{{ $t('plugin_iperf3.server') }}</h2>
        </div>
        <v-card class="pa-4 mb-2">
          <v-text-field
            v-model.number="serverPort"
            type="number"
            :label="$t('plugin_iperf3.port_label')"
            density="compact"
            variant="outlined"
            style="max-width: 200px"
          />
          <v-btn
            variant="text" density="comfortable" class="mr-2"
            @click="saveSettings"
          >
            {{ $t('plugin_iperf3.save_default_port') }}
          </v-btn>
          <v-btn
            v-if="!terminalActive"
            color="primary" density="comfortable"
            @click="startServer"
          >
            <v-icon small class="mr-1">mdi-play</v-icon>
            {{ $t('plugin_iperf3.start_server') }}
          </v-btn>
          <v-btn
            v-else
            color="error" density="comfortable"
            @click="closeTerminal"
          >
            <v-icon small class="mr-1">mdi-stop</v-icon>
            {{ $t('plugin_iperf3.stop_server') }}
          </v-btn>
          <p class="text-medium-emphasis mt-2">
            {{ $t('plugin_iperf3.server_hint') }}
          </p>
          <div v-if="terminalActive" ref="terminalContainer" style="width: 100%; height: 300px; padding: 8px; background: #000000; border-radius: 8px; margin-top: 12px"></div>
        </v-card>
      </v-container>

      <!-- Client Test Section -->
      <v-container fluid class="pt-2 pr-0 pl-0 pb-2">
        <div class="d-flex align-center ga-3 mb-4">
          <div style="width: 4px; height: 32px; border-radius: 2px; background: rgb(var(--v-theme-primary))"></div>
          <h2 class="font-weight-medium ma-0" style="font-weight: 600; line-height: 1.1">{{ $t('plugin_iperf3.client') }}</h2>
        </div>
        <v-card class="pa-4">
          <v-row dense>
            <v-col cols="12" sm="5">
              <v-text-field
                v-model="clientHost"
                :label="$t('plugin_iperf3.host_label')"
                density="compact" variant="outlined"
              />
            </v-col>
            <v-col cols="6" sm="3">
              <v-text-field
                v-model.number="clientPort"
                type="number"
                :label="$t('plugin_iperf3.port_label')"
                density="compact" variant="outlined"
              />
            </v-col>
            <v-col cols="6" sm="4">
              <v-text-field
                v-model.number="clientDuration"
                type="number"
                :label="$t('plugin_iperf3.duration_label')"
                density="compact" variant="outlined"
              />
            </v-col>
          </v-row>
          <v-btn
            color="primary" density="comfortable"
            :disabled="!clientHost"
            :loading="running"
            @click="runClientTest"
          >
            <v-icon small class="mr-1">mdi-speedometer</v-icon>
            {{ $t('plugin_iperf3.run_test') }}
          </v-btn>

          <v-card class="pa-3 mt-4" style="background: #000000; border-radius: 8px" v-if="clientOutput">
            <pre style="color: #e0e0e0; font-family: monospace; font-size: 12px; white-space: pre; overflow-x: auto; margin: 0">{{ clientOutput }}</pre>
          </v-card>
        </v-card>
      </v-container>
    </div>

    <!-- Overlay -->
    <v-overlay :model-value="overlay" class="align-center justify-center">
      <v-progress-circular color="onPrimary" size="64" indeterminate />
    </v-overlay>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue';
import { Terminal } from '@xterm/xterm';
import { FitAddon } from '@xterm/addon-fit';
import { ClipboardAddon } from '@xterm/addon-clipboard';
import { io } from 'socket.io-client';
import '@xterm/xterm/css/xterm.css';

const PLUGIN_NAME = 'iperf3';

const loading = ref(true);
const overlay = ref(false);
const running = ref(false);

const version = ref('');
const serverPort = ref(5201);
const clientHost = ref('');
const clientPort = ref(5201);
const clientDuration = ref(10);
const clientOutput = ref('');

let resizeHandler = null;
const terminalContainer = ref(null);
const terminalActive = ref(false);
let term = null;
let fitAddon = null;
let clipboardAddon = null;
let socket = null;
let terminalSessionId = null;

const getAuthHeaders = () => ({
  Authorization: 'Bearer ' + localStorage.getItem('authToken'),
});

const fetchVersion = async () => {
  try {
    const res = await fetch('/api/v1/mos/plugins/query', {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        command: 'iperf3',
        args: ['--version'],
        timeout: 5,
        parse_json: false,
      }),
    });
    if (res.ok) {
      const data = await res.json();
      if (data.success && data.output) {
        const lines = data.output.trim().split('\n');
        version.value = lines[0] || 'iperf3';
      }
    }
  } catch (e) {
    version.value = 'Failed to fetch version';
  }
};

const loadSettings = async () => {
  try {
    const res = await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      headers: getAuthHeaders(),
    });
    if (res.ok) {
      const data = await res.json();
      if (data && data.port !== undefined) {
        serverPort.value = data.port;
        clientPort.value = data.port;
      }
    }
  } catch (e) {
    console.error('Failed to fetch settings:', e);
    // falls back to the default declared in settings.json
  }
};

const saveSettings = async () => {
  try {
    await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ port: serverPort.value }),
    });
  } catch (e) {
    console.error('Failed to save settings:', e);
  }
};

const runClientTest = async () => {
  if (!clientHost.value) return;
  running.value = true;
  clientOutput.value = '';
  try {
    const res = await fetch('/api/v1/mos/plugins/query', {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        command: 'iperf3',
        args: ['-c', clientHost.value, '-p', String(clientPort.value), '-t', String(clientDuration.value)],
        timeout: clientDuration.value + 10,
        parse_json: false,
      }),
    });
    if (res.ok) {
      const data = await res.json();
      clientOutput.value = data.output || 'No output.';
    } else {
      clientOutput.value = 'Test failed to run.';
    }
  } catch (e) {
    clientOutput.value = 'Test failed to run.';
  } finally {
    running.value = false;
  }
};

const startServer = async () => {
  terminalActive.value = true;
  await nextTick();

  try {
    const res = await fetch('/api/v1/terminal/create', {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        command: '/usr/bin/iperf3',
        args: ['-s', '-p', String(serverPort.value)],
        cwd: '/root',
      }),
    });

    if (!res.ok) {
      throw new Error('Failed to create terminal session');
    }

    const session = await res.json();
    terminalSessionId = session.sessionId;

    fitAddon = new FitAddon();
    clipboardAddon = new ClipboardAddon();

    term = new Terminal({ cursorBlink: true, fontFamily: 'monospace', fontSize: 14 });
    term.loadAddon(fitAddon);
    term.loadAddon(clipboardAddon);
    term.open(terminalContainer.value);
    term.focus();
    fitAddon.fit();

    term.onSelectionChange(() => {
      if (!term.hasSelection()) return;
      const selected = term.getSelection();

      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(selected);
      } else {
        const textarea = document.createElement('textarea');
        textarea.value = selected;
        textarea.style.cssText = 'position:fixed;opacity:0';
        document.body.appendChild(textarea);
        textarea.focus();
        textarea.select();
        try {
          document.execCommand('copy');
        } catch (e) {}
        document.body.removeChild(textarea);
      }
    });

    socket = io('/terminal', { path: '/api/v1/socket.io/' });

    socket.on('connect', () => {
      socket.emit('join-session', {
        sessionId: terminalSessionId,
        token: localStorage.getItem('authToken'),
      });
    });

    socket.on('session-joined', () => {
      fitAddon.fit();
      socket.emit('terminal-resize', { cols: term.cols, rows: term.rows });
    });

    socket.on('terminal-output', (data) => {
      term.write(data);
    });

    term.onData((data) => {
      socket.emit('terminal-input', data);
    });

    term.onResize(({ cols, rows }) => {
      socket.emit('terminal-resize', { cols, rows });
    });

    resizeHandler = () => {
      if (fitAddon) fitAddon.fit();
    };
    window.addEventListener('resize', resizeHandler);

    socket.on('disconnect', () => {
      if (term) term.write('\r\nConnection closed.\r\n');
    });
  } catch (e) {
    console.error('Failed to start iperf3 server:', e);
    terminalActive.value = false;
  }
};

const closeTerminal = () => {
  if (resizeHandler) {
    window.removeEventListener('resize', resizeHandler);
    resizeHandler = null;
  }
  if (socket) {
    socket.emit('leave-session');
    socket.disconnect();
    socket = null;
  }
  if (term) {
    term.dispose();
    term = null;
  }
  if (fitAddon) {
    fitAddon.dispose();
    fitAddon = null;
  }
  if (clipboardAddon) {
    clipboardAddon.dispose();
    clipboardAddon = null;
  }
  terminalSessionId = null;
  terminalActive.value = false;
};

onMounted(async () => {
  try {
    await fetchVersion();
    await loadSettings();
  } catch (e) {
    console.error('Failed to initialize:', e);
  } finally {
    loading.value = false;
  }
});

onUnmounted(() => {
  closeTerminal();
});
</script>
