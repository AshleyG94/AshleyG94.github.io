<template>
<div class = "video-box">
    <div class = "video">
        <video
            ref="videoElement"
            v-bind:src="currentUrl"
            autoplay
            muted
            loop
            playsinline
            webkit-playsinline
            preload="metadata"
            @error="onError"
        >
        </video>
    </div>
    <div v-if="workingCount > 1" class="video-nav">
        <button type="button" aria-label="Previous sign" @click="step(-1)">&#8249;</button>
        <span>{{ position }} / {{ workingCount }}</span>
        <button type="button" aria-label="Next sign" @click="step(1)">&#8250;</button>
    </div>
</div>
</template>

<script setup>
import { ref, computed } from "vue";

const { videos } = defineProps({ videos: {type: Array, required: true} });
const currentIndex = ref(0)
const failed = ref(new Set())
const lastDirection = ref(1)
const currentUrl = computed(() => videos[currentIndex.value]);

const workingCount = computed(() => videos.length - failed.value.size);
// 1-based position among the videos that haven't failed to load
const position = computed(() =>
    videos.slice(0, currentIndex.value + 1).filter((_, i) => !failed.value.has(i)).length
);

// Move to the next video in `direction` that hasn't failed, wrapping around.
function step(direction) {
    lastDirection.value = direction;
    for (let n = 1; n < videos.length; n++) {
        const i = (currentIndex.value + direction * n + videos.length) % videos.length;
        if (!failed.value.has(i)) {
            currentIndex.value = i;
            return;
        }
    }
}

function onError(){
    failed.value = new Set(failed.value).add(currentIndex.value);
    step(lastDirection.value);
}
</script>

<style scoped>
.video-nav {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    margin-top: 10px;
    color: #777;
    font-size: 14px;
}

.video-nav button {
    width: 40px;
    height: 40px;
    border: none;
    border-radius: 50%;
    background-color: #ddd;
    color: #555;
    font-size: 24px;
    line-height: 1;
    cursor: pointer;
}

.video-nav button:hover {
    background-color: #ccc;
}
</style>
