<script setup lang="ts">
import { ref } from 'vue';
import { 
  Home, 
  ClipboardList, 
  Cpu, 
  User, 
  Search, 
  Bell, 
  ArrowRight, 
  Activity, 
  ShieldAlert,
  CheckCircle2,
  Clock,
  ChevronRight,
  Filter,
  Settings,
  LogOut,
  BadgeCheck,
  Zap,
  MapPin,
  Battery,
  RefreshCw,
  MemoryStick,
  Router,
  Power
} from 'lucide-vue-next';

const activeTab = ref('home');
const selectedTask = ref<any>(null);
const selectedDevice = ref<any>(null);

const tabs = [
  { id: 'home', name: '首页', icon: Home },
  { id: 'tasks', name: '任务', icon: ClipboardList },
  { id: 'equipment', name: '设备', icon: Cpu },
  { id: 'profile', name: '个人', icon: User },
];

const tasks = [
  { id: 1, title: 'Firmware Update K-772', time: '2023-10-24 14:30', status: 'in-progress', progress: 65, strategy: 'Delta-Packet', units: 1240 },
  { id: 2, title: 'Core Module Patch V2', time: '2023-10-25 09:00', status: 'pending', progress: 0, strategy: 'Full-Image', units: 450 },
];

const completedTasks = [
  { id: 3, title: 'Security Protocol A-9', time: '2小时前完成', units: '3.2k', success: '100%' },
  { id: 4, title: 'Kernel Optimization', time: '5小时前完成', units: '156', success: '100%' },
];

const devices = [
  { 
    id: 'ZLHZE561HT0D02195', 
    model: 'ZE60GA', 
    type: '新小型挖掘机 (ZE0N4)', 
    sim: '1441449067532', 
    terminal: '157D326030157', 
    status: 'pending', 
    category: '土方机械', 
    updated: '2m ago',
    image: 'https://lh3.googleusercontent.com/aida-public/AB6AXuCQ9dg-arxfYsTaR5lr-BaGMY0rc6LiYoh6CNxCoePk6WfHrERVKDixwX4i_rbwyN5wQlxk-QRusFnEwnsRE6H2CcIMgQM_LhtIR2nETKBOZBha0yXmGaIguHQnmptELN6atAkhv51mNAKuOh-Z2VEhVGw9VXmXxlBWxwHIN_UZLrzdPa2TitWUpTlDdahl6T2i_4Ms9zXyc9_TQcEO5VDaU1e_z11L6rDWcspRV3drKwp9aRHTN-hRdcmnsXFWwOwEtVz4TO0vZ0Fh'
  },
  { 
    id: 'ZLHZE860GT9D01082', 
    model: 'ZE75GA', 
    type: '中型挖掘机 (ZE0N2)', 
    sim: '1441449088214', 
    terminal: '157D326040881', 
    status: 'active', 
    category: '土方机械', 
    updated: '15m ago',
    image: 'https://lh3.googleusercontent.com/aida-public/AB6AXuDWhohXDZ3WxAh6qTAIXsa9XJaux8EhIsYYhCeKegKFtl5CRHY2bJONrORMrvBtutgPNKPj36rxQnveXzsfIiLiwkY1AWVBD_YHl0sqY_rrdQI_YXL8YvlPSG40AnUmgYP1e5-P7e9EOK3nBUDkRae32UOTb4MxC3V6M_BUC9gSdE3C09FVE_TcNdie_8xgxV7hC8FAN1FK6Dyyboa6tUxpgp-TkOQSVj92VyrAgubftoIDLE3_TQm7slopSVPkND2YBgKIwdd-fN_W'
  },
  { 
    id: 'ZLHZE215EHT0E00452', 
    model: 'ZE215E', 
    type: '履带挖掘机 (ZE0N5)', 
    sim: '1441449022511', 
    terminal: '-', 
    status: 'offline', 
    category: '特种机械', 
    updated: '1h ago',
    image: 'https://lh3.googleusercontent.com/aida-public/AB6AXuABTFkC2gdFs-5ARWDXeRUR0rzpAzCwGS3q5IzhRwwHCFVfbFdKxggz4HkfZSF14esWnGiR4Q9_q8Hz8qj51VJz191XPxITYfCrs1GEg1-fcgqiWs1x64b97KBJDZM5KZUKZaqBozMO_R7ZPGXGAjPIDyGPN4fCnfgMitT-34c5DHymrEFmRR_IsO8Z34-vxbEtLG1dFKY19bZNDlDAXVwW-7froxwZSgEp88N0RV4yfvJRfYvOXLejJeKw6R3AfAiSx3ey2IRnqjgD'
  },
];

const navigateToTask = (task: any) => {
  selectedTask.value = task;
};

const navigateToDevice = (device: any) => {
  selectedDevice.value = device;
};

const backToTasks = () => {
  selectedTask.value = null;
};

const backToEquipment = () => {
  selectedDevice.value = null;
};

</script>

<template>
  <div class="min-h-screen bg-surface flex flex-col max-w-[430px] mx-auto relative overflow-x-hidden">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-surface/80 backdrop-blur-xl border-b border-outline-variant/10 px-6 h-16 flex justify-between items-center">
      <div v-if="selectedTask || selectedDevice" class="flex items-center gap-3">
        <button @click="selectedTask ? backToTasks() : backToEquipment()" class="p-2 hover:bg-surface-container-low rounded-lg transition-colors">
          <ChevronRight class="rotate-180 text-primary" />
        </button>
        <h1 class="font-bold text-lg tracking-tight">{{ selectedTask ? '任务详情' : '设备详情' }}</h1>
      </div>
      <div v-else class="flex items-center gap-3">
        <Cpu class="text-primary" :size="24" />
        <h1 class="font-bold tracking-tighter text-xl text-primary uppercase">ZOOMLION</h1>
      </div>
      
      <div class="flex items-center gap-2">
        <button v-if="selectedDevice" class="p-2 hover:bg-surface-container-low rounded-lg transition-colors">
          <RefreshCw class="text-primary" :size="20" />
        </button>
        <template v-else>
          <button class="p-2 hover:bg-surface-container-low rounded-lg transition-colors">
            <Search class="text-on-surface-variant" :size="20" />
          </button>
          <button class="p-2 hover:bg-surface-container-low rounded-lg transition-colors">
            <Bell class="text-on-surface-variant" :size="20" />
          </button>
        </template>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 pb-24 relative">
      <div class="absolute inset-0 kinetic-grid pointer-events-none"></div>

      <!-- HOME TAB -->
      <div v-if="activeTab === 'home'" class="px-6 py-8 space-y-8">
        <!-- Hero Section -->
        <section class="relative rounded-xl overflow-hidden bg-surface-container-low min-h-[220px] flex items-center group">
          <div class="absolute inset-0 z-0 opacity-40">
            <img 
              src="https://lh3.googleusercontent.com/aida-public/AB6AXuAMcxkvOPtuCDUGJMtu569p0vxaUDuGTku-77zFsbR1uZAfe5WaxKf-5QmbSJThWPBeZ-Eimco-prExp8oaJuDhFqdY4AfMy0hgLWwiIJXRZuyghYgp8PSXnH6qdk3QVmm99Jqrs1dwgLZMlAlW3SVMtSLJMtnSFXDwvG2RpE_skFXvm0WXzxP2hHxnVRpMAGeXGAfTYK-yda9mfJUHMZKL9X-dm7owfMuFuzfz9a7h4UNHoF_bCg4VxhPBlyWIlKtbjDcPuOMswnU_" 
              alt="Industrial machinery"
              class="w-full h-full object-cover"
              referrerpolicy="no-referrer"
            />
          </div>
          <div class="absolute inset-0 hero-gradient opacity-10 z-10"></div>
          <div class="relative z-20 p-8 w-full">
            <div class="inline-flex items-center gap-2 px-2 py-1 bg-primary-container/20 rounded mb-4">
              <span class="w-2 h-2 rounded-full bg-primary-container animate-pulse"></span>
              <span class="text-[10px] font-bold text-primary tracking-widest uppercase">Operational Status: Optimal</span>
            </div>
            <h2 class="text-4xl font-bold tracking-tighter text-on-surface mb-2 leading-none">PRECISION<br/>EQUIPMENT</h2>
            <p class="text-on-surface-variant max-w-[200px] text-xs">Industrial fleet monitoring and hardware terminal management system.</p>
          </div>
        </section>

        <!-- Quick Action Cards -->
        <section class="grid grid-cols-2 gap-4">
          <div @click="activeTab = 'tasks'" class="bg-surface-container-lowest rounded-xl p-5 border border-outline-variant/15 flex flex-col justify-between aspect-square group cursor-pointer hover:bg-surface-container-low transition-colors">
            <div class="flex justify-between items-start">
              <div class="p-3 bg-primary-container/20 rounded-lg text-primary">
                <ClipboardList :size="20" />
              </div>
              <span class="text-[10px] font-bold text-outline-variant">01</span>
            </div>
            <div>
              <h3 class="text-sm font-bold tracking-tight text-on-surface leading-tight mb-1">任务</h3>
              <p class="text-[10px] text-on-surface-variant">System Upgrade (系统升级)</p>
            </div>
          </div>
          <div @click="activeTab = 'equipment'" class="bg-surface-container-lowest rounded-xl p-5 border border-outline-variant/15 flex flex-col justify-between aspect-square group cursor-pointer hover:bg-surface-container-low transition-colors">
            <div class="flex justify-between items-start">
              <div class="p-3 bg-primary-container/20 rounded-lg text-primary">
                <RefreshCw :size="20" />
              </div>
              <span class="text-[10px] font-bold text-outline-variant">02</span>
            </div>
            <div>
              <h3 class="text-sm font-bold tracking-tight text-on-surface leading-tight mb-1">设备</h3>
              <p class="text-[10px] text-on-surface-variant">System Upgrade (系统升级)</p>
            </div>
          </div>
        </section>

        <!-- Analytics Dashboard -->
        <section class="space-y-4">
          <div class="flex justify-between items-end">
            <div>
              <span class="text-[10px] font-bold text-primary uppercase tracking-widest">Analytics Dashboard</span>
              <h2 class="text-xl font-bold tracking-tight text-on-surface">升级中</h2>
            </div>
            <button class="text-[10px] font-bold text-primary flex items-center gap-1 uppercase tracking-widest">
              View Report <ArrowRight :size="12" />
            </button>
          </div>
          
          <div class="bg-surface-container-lowest rounded-xl p-6 border border-outline-variant/15 relative overflow-hidden">
            <div class="absolute top-0 right-0 p-4 opacity-5">
              <Zap :size="80" />
            </div>
            <div class="grid grid-cols-2 gap-y-6 gap-x-4">
              <div>
                <div class="text-[10px] font-bold text-outline uppercase mb-1 tracking-widest">任务数</div>
                <div class="text-3xl font-bold text-on-surface tracking-tighter">24<span class="text-xs font-normal text-outline ml-1">TASKS</span></div>
              </div>
              <div>
                <div class="text-[10px] font-bold text-outline uppercase mb-1 tracking-widest">设备数</div>
                <div class="text-3xl font-bold text-on-surface tracking-tighter">1,284<span class="text-xs font-normal text-outline ml-1">UNITS</span></div>
              </div>
              <div>
                <div class="text-[10px] font-bold text-outline uppercase mb-1 tracking-widest">任务成功率</div>
                <div class="text-3xl font-bold text-primary tracking-tighter">99.8%</div>
              </div>
              <div>
                <div class="text-[10px] font-bold text-outline uppercase mb-1 tracking-widest">升级中设备数</div>
                <div class="text-3xl font-bold text-on-surface tracking-tighter">852<span class="text-xs font-normal text-outline ml-1">UNITS</span></div>
              </div>
            </div>
            <div class="mt-6 pt-4 border-t border-outline-variant/15">
              <div class="flex justify-between items-center mb-2">
                <span class="text-[10px] font-bold text-on-surface-variant uppercase tracking-widest">整体升级进度</span>
                <span class="text-[10px] font-bold text-primary">72%</span>
              </div>
              <div class="h-2 w-full bg-surface-container-high rounded-full overflow-hidden">
                <div class="h-full bg-primary-container w-[72%] shadow-[0_0_8px_rgba(170,204,14,0.4)]"></div>
              </div>
            </div>
          </div>

          <!-- Alert Card -->
          <div class="bg-primary rounded-xl p-6 text-on-primary flex flex-col justify-between">
            <div>
              <ShieldAlert class="mb-2" :size="24" />
              <h4 class="font-bold text-lg leading-tight mb-2">Maintenance Alert</h4>
              <p class="text-xs opacity-80">Cabinet #042 requires terminal validation in the next 4 hours.</p>
            </div>
            <button class="mt-4 py-2 bg-primary-container text-on-primary-container rounded-lg text-[10px] font-bold uppercase tracking-widest active:scale-95 transition-transform">
              Acknowledge
            </button>
          </div>
        </section>
      </div>

      <!-- TASKS TAB -->
      <div v-else-if="activeTab === 'tasks'" class="px-6 py-6 space-y-6">
        <template v-if="!selectedTask">
          <section class="grid grid-cols-2 gap-3">
            <div class="bg-surface-container-low p-4 rounded-xl flex flex-col justify-between h-28 relative overflow-hidden">
              <div class="z-10">
                <p class="text-[10px] font-bold uppercase tracking-widest text-on-surface-variant mb-0.5">活跃升级任务</p>
                <p class="text-2xl font-bold text-primary">04</p>
              </div>
              <div class="absolute right-[-8px] bottom-[-8px] opacity-10">
                <RefreshCw :size="60" />
              </div>
            </div>
            <div class="bg-primary-container p-4 rounded-xl flex flex-col justify-between h-28 relative overflow-hidden">
              <div class="z-10">
                <p class="text-[10px] font-bold uppercase tracking-widest text-on-primary-container mb-0.5">本周已完成</p>
                <p class="text-2xl font-bold text-on-primary-container">128</p>
              </div>
              <div class="absolute right-[-8px] bottom-[-8px] opacity-20">
                <CheckCircle2 :size="60" />
              </div>
            </div>
          </section>

          <section class="space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="text-[11px] font-bold uppercase tracking-[0.15em] text-outline flex items-center gap-2">
                <span class="w-1.5 h-1.5 bg-primary rounded-full animate-pulse"></span>
                进行中与待处理
              </h2>
              <span class="text-[9px] font-medium text-outline">SORT: PRIORITY</span>
            </div>

            <div v-for="task in tasks" :key="task.id" @click="navigateToTask(task)" class="bg-surface-container-lowest border-l-4 p-4 rounded-xl dot-grid group active:opacity-80 transition-opacity shadow-sm cursor-pointer" :class="task.status === 'in-progress' ? 'border-primary' : 'border-on-surface-variant'">
              <div class="flex justify-between items-start mb-3">
                <div class="max-w-[70%]">
                  <h3 class="font-bold text-[15px] text-on-surface tracking-tight truncate">{{ task.title }}</h3>
                  <p class="text-[10px] font-medium text-on-surface-variant flex items-center gap-1 mt-0.5">
                    <Clock :size="12" /> {{ task.time }}
                  </p>
                </div>
                <span class="px-2 py-0.5 rounded-full text-[9px] font-bold uppercase tracking-tighter shrink-0" :class="task.status === 'in-progress' ? 'bg-primary-container text-on-primary-container' : 'bg-surface-container-high text-on-surface-variant'">
                  {{ task.status === 'in-progress' ? '进行中' : '待处理' }}
                </span>
              </div>
              <div class="grid grid-cols-2 gap-4 mb-3">
                <div>
                  <p class="text-[9px] font-bold uppercase text-outline mb-0.5">升级策略</p>
                  <p class="text-xs font-semibold text-on-surface">{{ task.strategy }}</p>
                </div>
                <div class="text-right">
                  <p class="text-[9px] font-bold uppercase text-outline mb-0.5">设备数</p>
                  <p class="text-xs font-semibold text-on-surface">{{ task.units }} <span class="text-[9px] text-outline font-normal">UNITS</span></p>
                </div>
              </div>
              <div v-if="task.status === 'in-progress'" class="w-full bg-surface-container rounded-full h-1 mt-1">
                <div class="bg-primary h-1 rounded-full" :style="{ width: task.progress + '%' }"></div>
              </div>
              <div v-if="task.status === 'in-progress'" class="flex justify-between mt-1.5">
                <span class="text-[9px] font-bold text-primary tracking-wider">{{ task.progress }}% CALIBRATED</span>
                <span class="text-[9px] font-bold text-outline">EST. 12 MINS</span>
              </div>
            </div>
          </section>

          <section class="space-y-3">
            <h2 class="text-[11px] font-bold uppercase tracking-[0.15em] text-outline flex items-center gap-2">
              <Activity :size="12" /> 已完成
            </h2>
            <div v-for="task in completedTasks" :key="task.id" class="bg-surface-container-low p-3.5 rounded-xl opacity-90 border-l-4 border-outline-variant">
              <div class="flex justify-between items-center">
                <div class="flex items-center gap-3">
                  <div class="bg-outline-variant/15 p-1.5 rounded-lg">
                    <CheckCircle2 class="text-primary" :size="18" />
                  </div>
                  <div>
                    <h3 class="font-bold text-xs text-on-surface">{{ task.title }}</h3>
                    <p class="text-[9px] text-outline uppercase">{{ task.time }}</p>
                  </div>
                </div>
                <div class="text-right">
                  <p class="text-[11px] font-bold text-on-surface">{{ task.units }} <span class="text-[9px] text-outline font-normal">UNITS</span></p>
                  <p class="text-[9px] text-primary uppercase font-bold tracking-tighter">{{ task.success }} 成功</p>
                </div>
              </div>
            </div>
          </section>
        </template>

        <!-- Task Detail View -->
        <template v-else>
          <section class="flex flex-col gap-6">
            <div class="flex flex-col gap-2">
              <div class="flex justify-between items-start">
                <h2 class="text-2xl font-bold leading-tight tracking-tight uppercase">{{ selectedTask.title.split(' ').slice(0, 2).join(' ') }}<br/>{{ selectedTask.title.split(' ').slice(2).join(' ') }}</h2>
                <span class="bg-primary-container text-on-primary-container px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-widest flex items-center gap-1">
                  <RefreshCw :size="12" class="animate-spin" /> In Progress
                </span>
              </div>
              <p class="text-on-surface-variant text-[10px] tracking-wider uppercase">System Protocol: REV_4.92.0_X</p>
            </div>

            <div class="bg-surface-container-low p-5 rounded-xl border-l-4 border-primary shadow-sm">
              <div class="flex justify-between items-end mb-4">
                <div class="flex flex-col">
                  <span class="text-[10px] font-bold uppercase tracking-widest text-on-surface-variant">Real-time Progress</span>
                  <span class="text-3xl font-bold">{{ selectedTask.progress }}<span class="text-lg ml-0.5">%</span></span>
                </div>
                <div class="text-right">
                  <span class="text-[10px] font-bold text-primary block uppercase">806 / 1,240</span>
                  <span class="text-[10px] text-on-surface-variant">Devices Synced</span>
                </div>
              </div>
              <div class="h-3 w-full bg-surface-container-highest rounded-full overflow-hidden flex">
                <div class="h-full bg-primary" :style="{ width: selectedTask.progress + '%' }"></div>
                <div class="h-full bg-primary-container opacity-50" style="width: 5%"></div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div class="bg-surface-container-lowest p-4 rounded-xl border border-outline-variant/15">
                <Clock class="text-primary mb-2" :size="20" />
                <p class="text-[10px] font-bold text-on-surface-variant uppercase tracking-widest">Start Time</p>
                <p class="text-sm font-semibold mt-1">08:45 AM UTC</p>
              </div>
              <div class="bg-surface-container-lowest p-4 rounded-xl border border-outline-variant/15">
                <Activity class="text-primary mb-2" :size="20" />
                <p class="text-[10px] font-bold text-on-surface-variant uppercase tracking-widest">Est. Duration</p>
                <p class="text-sm font-semibold mt-1">02:45:00</p>
              </div>
            </div>

            <div class="bg-surface-container-lowest p-5 rounded-xl border border-outline-variant/15 relative overflow-hidden">
              <div class="absolute top-0 right-0 p-2 opacity-5">
                <MemoryStick :size="60" />
              </div>
              <h3 class="text-[10px] font-bold uppercase tracking-[0.2em] text-on-surface-variant mb-3 flex items-center gap-2">
                <span class="w-1 h-3 bg-primary"></span> Upgrade Strategy
              </h3>
              <div class="flex flex-col gap-2">
                <div class="flex justify-between items-center">
                  <span class="text-sm font-bold text-primary">{{ selectedTask.strategy }} v.2</span>
                  <span class="text-[10px] px-2 py-0.5 bg-surface-container-low text-on-surface-variant rounded font-bold">OPTIMIZED</span>
                </div>
                <p class="text-xs text-on-surface-variant leading-relaxed">
                  Binary difference mapping used to minimize bandwidth consumption. Only modified blocks are transmitted across the industrial mesh network, reducing downtime by <span class="text-on-surface font-semibold">42%</span>.
                </p>
              </div>
            </div>

            <button class="w-full h-14 bg-hero-gradient text-on-primary font-bold uppercase tracking-[0.25em] text-sm rounded-xl flex items-center justify-center gap-2 shadow-lg active:scale-95 transition-transform">
              Pause Deployment
              <Power :size="18" />
            </button>
          </section>
        </template>
      </div>

      <!-- EQUIPMENT TAB -->
      <div v-else-if="activeTab === 'equipment'" class="px-6 py-4 space-y-6">
        <template v-if="!selectedDevice">
          <div class="relative flex items-center gap-3">
            <div class="flex-1 bg-surface-container-low rounded-xl px-4 py-3 flex items-center gap-3">
              <Search class="text-outline" :size="18" />
              <input class="bg-transparent border-none focus:ring-0 text-sm w-full placeholder:text-outline/60" placeholder="输入机号、SIM、终端编号" type="text"/>
            </div>
            <button class="bg-surface-container-low p-3 rounded-xl hover:bg-surface-container-highest transition-colors">
              <Filter class="text-primary" :size="20" />
            </button>
          </div>

          <div class="flex gap-2 overflow-x-auto no-scrollbar pb-1">
            <span class="px-4 py-1.5 rounded-full bg-primary-container text-on-primary-container text-[11px] font-bold uppercase tracking-wider whitespace-nowrap">全部 (128)</span>
            <span class="px-4 py-1.5 rounded-full bg-surface-container-low text-on-surface-variant text-[11px] font-bold uppercase tracking-wider whitespace-nowrap">未调试 (42)</span>
            <span class="px-4 py-1.5 rounded-full bg-surface-container-low text-on-surface-variant text-[11px] font-bold uppercase tracking-wider whitespace-nowrap">在线 (86)</span>
          </div>

          <div class="space-y-4">
            <div v-for="device in devices" :key="device.id" @click="navigateToDevice(device)" class="relative bg-surface-container-lowest rounded-xl overflow-hidden group cursor-pointer border border-outline-variant/10">
              <div class="absolute inset-0 dot-grid pointer-events-none"></div>
              <div class="p-5 relative z-10 space-y-4">
                <div class="flex justify-between items-start">
                  <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-lg overflow-hidden bg-surface-container-low flex-shrink-0">
                      <img :src="device.image" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                    </div>
                    <div class="space-y-1">
                      <h3 class="text-sm font-bold text-on-surface tracking-tight">{{ device.id }}</h3>
                      <div class="flex items-center gap-2">
                        <span class="text-[10px] font-bold px-2 py-0.5 rounded uppercase" :class="device.status === 'active' ? 'bg-primary-container text-on-primary-container' : device.status === 'offline' ? 'bg-red-100 text-red-700' : 'bg-surface-container-high text-on-surface-variant'">
                          {{ device.status === 'active' ? '已激活' : device.status === 'offline' ? '离线' : '未调试' }}
                        </span>
                        <span class="text-outline text-[10px] font-medium">{{ device.model }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="w-10 h-10 rounded-full bg-surface-container-low flex items-center justify-center text-primary transition-transform group-active:scale-90">
                    <ChevronRight :size="20" />
                  </div>
                </div>
                <div class="grid grid-cols-1 gap-2.5">
                  <div class="flex items-center justify-between">
                    <span class="text-[11px] font-bold text-outline uppercase tracking-wide">机型信息</span>
                    <span class="text-[12px] text-on-surface font-medium">{{ device.type }}</span>
                  </div>
                  <div class="flex items-center justify-between">
                    <span class="text-[11px] font-bold text-outline uppercase tracking-wide">SIM卡号</span>
                    <span class="text-[12px] text-on-surface font-medium tabular-nums">{{ device.sim }}</span>
                  </div>
                </div>
                <div class="pt-3 flex items-center justify-between border-t border-outline-variant/15">
                  <div class="flex items-center gap-2 text-on-surface-variant">
                    <MemoryStick :size="16" />
                    <span class="text-[12px] font-medium">{{ device.category }}</span>
                  </div>
                  <span class="text-[10px] text-outline uppercase">Updated {{ device.updated }}</span>
                </div>
              </div>
            </div>
          </div>
        </template>

        <!-- Device Detail View -->
        <template v-else>
          <section class="space-y-5">
            <div class="bg-surface-container-lowest rounded-xl p-5 border border-outline-variant/30 relative overflow-hidden group">
              <div class="absolute top-0 right-0 w-32 h-32 bg-primary/5 rounded-full -mr-16 -mt-16 blur-3xl"></div>
              <div class="relative z-10">
                <div class="flex justify-between items-start mb-6">
                  <div>
                    <p class="text-[10px] font-bold uppercase tracking-[0.2em] text-outline mb-1.5 flex items-center gap-1.5">
                      <span class="w-1.5 h-1.5 bg-primary/40 rounded-full"></span>
                      Device ID Reference
                    </p>
                    <h2 class="text-xl font-bold text-on-surface leading-tight tracking-tight break-all">{{ selectedDevice.id }}</h2>
                  </div>
                  <span class="bg-primary-container/20 text-on-primary-container border border-primary-container/30 px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider flex items-center gap-1">
                    <span class="w-1 h-1 bg-primary rounded-full animate-pulse"></span>
                    在线
                  </span>
                </div>
                <div class="grid grid-cols-2 gap-4 pt-4 border-t border-outline-variant/20">
                  <div>
                    <p class="text-[9px] font-bold text-outline uppercase tracking-wider mb-2">Signal Strength</p>
                    <div class="flex gap-1 items-end h-4">
                      <div class="h-1.5 w-1.5 bg-primary rounded-sm"></div>
                      <div class="h-2.5 w-1.5 bg-primary rounded-sm"></div>
                      <div class="h-3.5 w-1.5 bg-primary rounded-sm"></div>
                      <div class="h-4 w-1.5 bg-outline-variant/40 rounded-sm"></div>
                    </div>
                  </div>
                  <div>
                    <p class="text-[9px] font-bold text-outline uppercase tracking-wider mb-1">Last Sync</p>
                    <p class="text-sm font-bold text-on-surface">12:45:08</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div class="col-span-2 bg-white p-4 rounded-xl border border-outline-variant/30">
                <div class="flex items-center gap-2 mb-3">
                  <MemoryStick class="text-primary" :size="18" />
                  <h3 class="text-[10px] font-bold text-outline uppercase tracking-widest">机型信息 Machine Model</h3>
                </div>
                <p class="text-base font-bold text-on-surface tracking-tight">ZX-SERIES INDUSTRIAL-V3</p>
              </div>
              <div class="bg-white p-4 rounded-xl border border-outline-variant/30">
                <div class="flex items-center gap-2 mb-2">
                  <RefreshCw class="text-primary" :size="16" />
                  <h3 class="text-[9px] font-bold text-outline uppercase tracking-widest">SIM卡号</h3>
                </div>
                <p class="text-xs font-bold text-on-surface break-all">{{ selectedDevice.sim }}</p>
              </div>
              <div class="bg-white p-4 rounded-xl border border-outline-variant/30">
                <div class="flex items-center gap-2 mb-2">
                  <BadgeCheck class="text-primary" :size="16" />
                  <h3 class="text-[9px] font-bold text-outline uppercase tracking-widest">终端编号</h3>
                </div>
                <p class="text-xs font-bold text-on-surface">TID-2024-9981</p>
              </div>
            </div>

            <div class="space-y-3">
              <h3 class="text-[11px] font-bold text-on-surface uppercase tracking-[0.15em] px-1 flex items-center gap-2">
                <span class="w-2.5 h-0.5 bg-primary rounded-full"></span>
                设备拓扑 Device Topology
              </h3>
              <div class="bg-white rounded-xl p-4 border border-outline-variant/30 space-y-4">
                <div class="flex items-center gap-3">
                  <div class="w-8 h-8 rounded-lg bg-primary flex items-center justify-center text-white shadow-sm z-10">
                    <MemoryStick :size="18" />
                  </div>
                  <div class="flex-1 border-b border-dashed border-outline-variant/40 pb-2 flex justify-between items-end">
                    <div>
                      <h4 class="text-xs font-bold text-on-surface">Main Controller</h4>
                      <p class="text-[9px] text-outline font-medium">Core Logic Unit</p>
                    </div>
                    <span class="text-[10px] font-bold text-primary-container bg-primary/10 px-2 py-0.5 rounded">v3.2.1-stable</span>
                  </div>
                </div>
                <div class="relative pl-4 space-y-4">
                  <div class="absolute left-0 top-[-16px] bottom-6 w-[1.5px] bg-outline-variant/30"></div>
                  <div v-for="node in ['Sensor Module A', 'Comm Gateway', 'Power Management']" :key="node" class="flex items-center gap-3 relative">
                    <div class="absolute left-[-16px] top-4 w-4 h-[1.5px] bg-outline-variant/30"></div>
                    <div class="w-7 h-7 rounded-lg bg-surface-container-low flex items-center justify-center text-on-surface-variant border border-outline-variant/20 z-10">
                      <component :is="node.includes('Sensor') ? Activity : node.includes('Comm') ? Router : Power" :size="14" />
                    </div>
                    <div class="flex-1 border-b border-dashed border-outline-variant/40 pb-2 flex justify-between items-end">
                      <div>
                        <h4 class="text-[11px] font-bold text-on-surface">{{ node }}</h4>
                        <p class="text-[8px] text-outline">System Interface</p>
                      </div>
                      <span class="text-[9px] font-bold text-on-surface-variant bg-surface-container-low px-1.5 py-0.5 rounded">v1.2.0</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="space-y-3">
              <div class="flex justify-between items-center px-1">
                <h3 class="text-[11px] font-bold text-on-surface uppercase tracking-[0.15em] flex items-center gap-2">
                  <span class="w-2.5 h-0.5 bg-primary rounded-full"></span>
                  实时遥测 Telemetry
                </h3>
                <span class="text-[9px] text-outline font-bold bg-surface-container-low px-2 py-0.5 rounded uppercase">0.5s POLLING</span>
              </div>
              <div class="space-y-2.5">
                <div class="flex items-center justify-between p-4 bg-white border border-outline-variant/20 rounded-xl">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-primary/5 rounded-lg flex items-center justify-center border border-primary/10">
                      <MapPin class="text-primary" :size="20" />
                    </div>
                    <div>
                      <p class="text-[11px] font-bold text-on-surface uppercase tracking-tight">GPS Signal</p>
                      <p class="text-[10px] text-outline font-medium">Satellites: 12</p>
                    </div>
                  </div>
                  <div class="text-right">
                    <p class="text-sm font-black text-primary tracking-tighter">EXCELLENT</p>
                    <p class="text-[8px] font-bold text-outline-variant uppercase">Lock Fixed</p>
                  </div>
                </div>
                <div class="flex items-center justify-between p-4 bg-white border border-outline-variant/20 rounded-xl">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-primary/5 rounded-lg flex items-center justify-center border border-primary/10">
                      <Battery class="text-primary" :size="20" />
                    </div>
                    <div>
                      <p class="text-[11px] font-bold text-on-surface uppercase tracking-tight">Battery Voltage</p>
                      <p class="text-[10px] text-outline font-medium">Direct Supply</p>
                    </div>
                  </div>
                  <div class="text-right">
                    <p class="text-sm font-black text-on-surface tracking-tighter">24.4V</p>
                    <p class="text-[8px] font-bold text-outline-variant uppercase">Nominal</p>
                  </div>
                </div>
              </div>
            </div>
          </section>
        </template>
      </div>

      <!-- PROFILE TAB -->
      <div v-else-if="activeTab === 'profile'" class="px-6 py-8 space-y-8">
        <section class="flex flex-col items-center">
          <div class="relative mb-4">
            <div class="w-24 h-24 rounded-xl hero-gradient flex items-center justify-center overflow-hidden shadow-sm">
              <img 
                src="https://lh3.googleusercontent.com/aida-public/AB6AXuDArDvTZDTvKEgXWAzq2eJeCPL7eZsX4JDFwiPrmx6DfaGowfomDx19_ErswxFcikZJ4K6CN7L-9C1Wrb1T8jPS6VrsZk16k_5jzrEsI2JyU2-0P9UeOckaeVko0GbvzVmKFItOYGg6rk_WHQ-R0sD-4oJJFg_rKq1ioEX17fpJ0svwcyAOsWdkPHKo87USiZrrOSk9QrZRyI1mn3kU9RSU9NH18w29EeE3boQ2SoWcaiC7Foe0idSjYL7SRviMHY_zdXjLMaOdfuOr" 
                alt="Profile"
                class="w-full h-full object-cover mix-blend-overlay opacity-80"
                referrerpolicy="no-referrer"
              />
              <User class="absolute text-white" :size="40" />
            </div>
            <div class="absolute -bottom-1 -right-1 bg-primary-container w-6 h-6 rounded-lg flex items-center justify-center border-2 border-surface">
              <BadgeCheck class="text-[12px] text-on-primary-container" :size="14" />
            </div>
          </div>
          <div class="text-center">
            <h2 class="text-2xl font-bold tracking-tight mb-1">张伟 (Zhang Wei)</h2>
            <div class="flex flex-col gap-1 items-center">
              <span class="text-[10px] font-bold uppercase tracking-widest text-primary px-2 py-0.5 bg-primary-container/20 rounded">ZL-2024-0812</span>
              <p class="text-on-surface-variant text-sm font-medium mt-1">智能物联事业部 (Smart IoT Division)</p>
            </div>
          </div>
        </section>

        <section class="grid grid-cols-2 gap-3">
          <div v-for="stat in [
            { label: '执行的任务数', value: '124', icon: Activity, color: 'text-primary' },
            { label: '总任务数', value: '156', icon: ClipboardList, color: 'text-on-surface' },
            { label: '任务成功率', value: '98.2', unit: '%', icon: Zap, color: 'text-on-surface' },
            { label: '累计在线时长', value: '1,420', unit: 'H', icon: Clock, color: 'text-on-surface' }
          ]" :key="stat.label" class="bg-surface-container-low p-4 rounded-xl relative overflow-hidden">
            <div class="dot-grid absolute inset-0"></div>
            <component :is="stat.icon" class="text-outline-variant mb-2" :size="14" />
            <div class="relative z-10">
              <p class="text-[10px] font-bold text-on-surface-variant uppercase tracking-tighter mb-1">{{ stat.label }}</p>
              <div class="flex items-baseline gap-1">
                <p class="text-2xl font-bold" :class="stat.color">{{ stat.value }}</p>
                <span v-if="stat.unit" class="text-xs font-bold text-outline">{{ stat.unit }}</span>
              </div>
            </div>
          </div>
        </section>

        <section class="space-y-4">
          <h3 class="text-[10px] font-bold text-outline uppercase tracking-[0.2em] px-1">SYSTEM CONFIGURATION</h3>
          <div class="bg-surface-container-low rounded-xl overflow-hidden">
            <button v-for="item in [
              { name: '个人资料', icon: User },
              { name: '安全中心', icon: ShieldAlert },
              { name: '系统设置', icon: Settings },
              { name: '帮助与反馈', icon: Activity }
            ]" :key="item.name" class="w-full flex items-center justify-between px-5 py-4 hover:bg-surface-container-high transition-colors active:scale-[0.98]">
              <div class="flex items-center gap-4">
                <div class="w-10 h-10 rounded-lg bg-surface-container-lowest flex items-center justify-center">
                  <component :is="item.icon" class="text-primary" :size="20" />
                </div>
                <span class="font-medium text-on-surface">{{ item.name }}</span>
              </div>
              <ChevronRight class="text-outline-variant" :size="20" />
            </button>
          </div>
        </section>
      </div>
    </main>

    <!-- Bottom Navigation -->
    <nav class="fixed bottom-0 left-0 w-full z-50 flex justify-around items-center px-4 py-3 pb-safe bg-surface/70 backdrop-blur-xl border-t border-outline-variant/15 shadow-[0_-4px_24px_rgba(26,28,28,0.04)]">
      <button 
        v-for="tab in tabs" 
        :key="tab.id"
        @click="activeTab = tab.id; selectedTask = null; selectedDevice = null"
        class="flex flex-col items-center justify-center px-4 py-1.5 transition-all duration-200 rounded-lg"
        :class="activeTab === tab.id ? 'bg-primary-container text-on-primary-container scale-100 shadow-sm' : 'text-on-surface-variant scale-95 opacity-60 hover:opacity-100'"
      >
        <component :is="tab.icon" class="mb-0.5" :size="20" />
        <span class="text-[10px] font-bold uppercase tracking-wider">{{ tab.name }}</span>
      </button>
    </nav>
  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
