<template>
    <div class="icons-comp">
        <p class="icon">{{ icon }}</p>
        <button @click="changeIcon">Сменить иконку</button>
        <p class="counter">Иконка обновлена: {{ updateCount }} раз</p>
    </div>
</template>

<script>
export default {
    data() {
        return {
            icon: '⭐',
            icons: ['⭐', '❤', '🔥', '🚀', '💡', '🎯', '👍', '👋'],
            currentIndex: 0,
            updateCount: 0
        };
    },
    // Хук updated() вызывается после каждого обновления DOM
    updated() {
        console.log('Компонент обновлен! Текущая иконка:', this.icon);
        this.updateCount++;

        // Анимация при обновлении
        this.animateIcon();
    },
    methods: {
        changeIcon() {
            this.currentIndex = (this.currentIndex + 1) % this.icons.length;
            this.icon = this.icons[this.currentIndex];
        },
        animateIcon() {
            const iconElement = this.$el.querySelector('.icon');
            if (iconElement) {
                iconElement.style.transform = 'scale(1.5)';
                setTimeout(() => {
                    iconElement.style.transform = 'scale(1)';
                }, 200);
            }
        }
    }
};
</script>

<style scoped>
.icons-comp {
    text-align: center;
    padding: 20px;
    margin: 20px 0;
    border: 2px solid #e0e0e0;
    border-radius: 10px;
    background-color: #f9f9f9;
}

.icon {
    font-size: 4rem;
    margin: 20px 0;
    transition: transform 0.3s ease;
    min-height: 80px;
    display: flex;
    align-items: center;
    justify-content: center;
}

button {
    padding: 12px 24px;
    font-size: 1.1rem;
    background-color: #42b883;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    margin: 10px;
    transition: background-color 0.3s ease;
}

button:hover {
    background-color: #359c6f;
}

.counter {
    color: #666;
    font-size: 0.9rem;
    margin-top: 15px;
}
</style>
