<script setup lang="ts">
import { search } from '@/api/system'
import { useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const keyword = ref((route.query.keyword as string) || '')
const loading = ref(false)
const songs = ref<any[]>([])
const artists = ref<any[]>([])
const playlists = ref<any[]>([])
const totalHits = ref(0)
const hasSearched = ref(false)

const activeTab = ref('all')

const doSearch = async () => {
  if (!keyword.value.trim()) return
  loading.value = true
  hasSearched.value = true
  try {
    const res: any = await search(keyword.value.trim())
    if (res.code === 0 && res.data) {
      songs.value = res.data.songs || []
      artists.value = res.data.artists || []
      playlists.value = res.data.playlists || []
      totalHits.value = res.data.totalHits || 0
    }
  } finally {
    loading.value = false
  }
}

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Enter') {
    router.replace({ query: { keyword: keyword.value } })
    doSearch()
  }
}

const goTo = (type: string, id: number) => {
  if (type === 'song') {
    // Navigate to song detail or library with highlight
    router.push('/library')
  } else if (type === 'artist') {
    router.push(`/artist/${id}`)
  } else if (type === 'playlist') {
    router.push(`/playlist/${id}`)
  }
}

const filteredItems = computed(() => {
  const all: any[] = []
  if (activeTab.value === 'all' || activeTab.value === 'song') {
    songs.value.forEach(s => all.push({ ...s, _type: 'song' }))
  }
  if (activeTab.value === 'all' || activeTab.value === 'artist') {
    artists.value.forEach(a => all.push({ ...a, _type: 'artist' }))
  }
  if (activeTab.value === 'all' || activeTab.value === 'playlist') {
    playlists.value.forEach(p => all.push({ ...p, _type: 'playlist' }))
  }
  return all
})

const typeLabel = (t: string) => ({ song: '歌曲', artist: '歌手', playlist: '歌单' }[t] || t)

onMounted(() => {
  if (keyword.value) doSearch()
})
</script>

<template>
  <div class="h-full flex flex-col">
    <!-- 搜索栏 -->
    <div class="px-8 pt-8 pb-4">
      <div class="relative max-w-2xl mx-auto">
        <icon-akar-icons:search
          class="absolute left-4 top-1/2 -translate-y-1/2 text-xl text-muted-foreground" />
        <input
          v-model="keyword"
          @keydown="handleKeydown"
          class="w-full pl-12 pr-4 py-4 text-lg rounded-2xl bg-secondary/50 border border-border
                 focus:outline-none focus:ring-2 focus:ring-primary/30 transition-all"
          placeholder="搜索歌曲、歌手、歌单..." />
      </div>
    </div>

    <!-- Tab 切换 -->
    <div v-if="hasSearched" class="px-8 pb-2">
      <div class="flex gap-1 max-w-2xl mx-auto">
        <button
          v-for="tab in [
            { key: 'all', label: '全部', count: totalHits },
            { key: 'song', label: '歌曲', count: songs.length },
            { key: 'artist', label: '歌手', count: artists.length },
            { key: 'playlist', label: '歌单', count: playlists.length },
          ]"
          :key="tab.key"
          @click="activeTab = tab.key"
          :class="[
            'px-4 py-2 rounded-full text-sm transition-colors',
            activeTab === tab.key
              ? 'bg-primary text-primary-foreground'
              : 'hover:bg-secondary text-muted-foreground',
          ]">
          {{ tab.label }} ({{ tab.count }})
        </button>
      </div>
    </div>

    <!-- 结果列表 -->
    <div class="flex-1 overflow-y-auto px-8 pb-8">
      <div v-if="loading" class="flex justify-center items-center py-20">
        <div class="animate-spin w-10 h-10 border-4 border-primary border-t-transparent rounded-full" />
      </div>

      <div v-else-if="!hasSearched" class="flex flex-col items-center justify-center py-20 text-muted-foreground">
        <icon-akar-icons:search class="text-6xl mb-4 opacity-30" />
        <p class="text-lg">输入关键词搜索</p>
      </div>

      <div v-else-if="totalHits === 0" class="flex flex-col items-center justify-center py-20 text-muted-foreground">
        <p class="text-lg">未找到与 "{{ keyword }}" 相关的结果</p>
      </div>

      <div v-else class="max-w-2xl mx-auto space-y-1">
        <div
          v-for="item in filteredItems"
          :key="item._type + '-' + item.id"
          @click="goTo(item._type, item.id)"
          class="flex items-center gap-4 p-3 rounded-xl hover:bg-secondary/50 cursor-pointer transition-colors group">
          <!-- 封面/头像 -->
          <div class="w-14 h-14 rounded-lg overflow-hidden bg-secondary flex-shrink-0">
            <img
              v-if="item.coverUrl"
              :src="item.coverUrl"
              class="w-full h-full object-cover"
              @error="($event.target as HTMLImageElement).style.display = 'none'" />
            <div v-if="!item.coverUrl" class="w-full h-full flex items-center justify-center text-2xl text-muted-foreground">
              {{ item._type === 'artist' ? '🎤' : item._type === 'playlist' ? '📋' : '🎵' }}
            </div>
          </div>

          <!-- 信息 -->
          <div class="flex-1 min-w-0">
            <p class="font-medium truncate">{{ item.title }}</p>
            <p class="text-sm text-muted-foreground truncate">
              {{ item.subtitle || item.extra || '' }}
            </p>
          </div>

          <!-- 类型标签 + 箭头 -->
          <div class="flex items-center gap-2 text-muted-foreground">
            <span class="text-xs px-2 py-1 rounded bg-secondary">{{ typeLabel(item._type) }}</span>
            <icon-akar-icons:chevron-right class="opacity-0 group-hover:opacity-100 transition-opacity" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
