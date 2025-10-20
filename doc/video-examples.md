<script setup>
    import posterImg from "/poster.png";
    import MyVideo from "./components/MyVideo.vue";
</script>

# Video Examples

## Directly Reference

<video src="/video.mp4" controls poster="/poster.png"></video>

## Manually Import

<video src="/video.mp4" controls :poster="posterImg"></video>

## Custom Component

<MyVideo />