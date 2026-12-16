<template>
    <div class="skill-card">
        <img v-if="icon" :src="icon" :alt="label">
        <div v-else class="badge">{{ label.slice(0, 3) }}</div>
        <p>{{ label }}</p>
    </div>
</template>

<script>
export default {
    name: 'SkillCard',
    props: {
        icon: { type: String, default: '' },
        label: { type: String, required: true },
    },
}
</script>

<style scoped>
.skill-card{
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    gap: var(--space-2);
    text-align: center;
}

img{
    max-height: 64px;
    max-width: 64px;
}

.badge{
    width: 64px;
    height: 64px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: var(--radius-md);
    background-color: var(--accent-skills-soft, var(--color-surface-alt));
    color: var(--color-text);
    font-weight: 600;
}

p{
    color: var(--color-text);
    font-size: 1rem;
    margin: 0;
}
</style>
