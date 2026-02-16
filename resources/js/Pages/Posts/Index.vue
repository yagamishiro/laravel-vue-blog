<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { Link } from '@inertiajs/vue3';
import { ref } from 'vue';
import axios from 'axios';

defineOptions({ layout: MainLayout });

const props = defineProps({
    posts: Object
});

const allPosts = ref(props.posts.data);
const nextPageUrl = ref(props.posts.next_page_url);
const isLoading = ref(false);

const getAvatarColor = (name) => {
    const colors = ['bg-primary', 'bg-success', 'bg-danger', 'bg-warning', 'bg-info', 'bg-secondary'];
    const index = name.charCodeAt(0) % colors.length;

    return colors[index];
};

const loadMore = async () => {
    if (!nextPageUrl.value || isLoading.value) return;

    isLoading.value = true;

    try {
        const response = await axios.get(nextPageUrl.value);

        allPosts.value.push(...response.data.data);

        nextPageUrl.value = response.data.next_page_url;
    } catch (error) {
        console.error("Failed to load more posts", error);
    } finally {
        isLoading.value = false;
    }
};
</script>

<template>
    <div class="bg-light min-vh-100 py-4">
        <div class="container">
            <div class="row justify-content-center">

                <div class="col-lg-7 col-md-10">

                    <div class="card border-0 shadow-sm mb-4">
                        <div class="card-body p-3">
                            <div class="d-flex align-items-center">
                                <div class="rounded-circle bg-secondary text-white d-flex align-items-center justify-content-center mr-3" style="width: 40px; height: 40px;">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
                                </div>

                                <Link href="/posts/create" class="flex-grow-1 text-decoration-none">
                                    <div class="bg-light rounded-pill px-3 py-2 text-muted border">
                                        What's on your mind?
                                    </div>
                                </Link>
                            </div>
                        </div>
                    </div>

                    <div v-for="post in allPosts" :key="post.id" class="card border-0 shadow-sm mb-4">
                        <div class="card-body p-4">

                            <div class="d-flex align-items-center mb-3">
                                <div class="rounded-circle text-white d-flex align-items-center justify-content-center mr-3" 
                                     :class="getAvatarColor(post.user.name)"
                                     style="width: 45px; height: 45px; font-weight: bold; font-size: 1.1rem;">
                                    {{ post.user.name.charAt(0).toUpperCase() }}
                                </div>
                                <div>
                                    <h6 class="font-weight-bold mb-0 text-dark">{{ post.user.name }}</h6>
                                    <small class="text-muted">
                                        {{ new Date(post.created_at).toLocaleDateString(undefined, { month: 'short', day: 'numeric' }) }}
                                    </small>
                                </div>
                            </div>

                            <Link :href="`/posts/${post.id}`" class="text-decoration-none text-dark">
                                <h5 class="font-weight-bold mb-2">{{ post.title }}</h5>
                                <p class="card-text text-dark" style="font-size: 0.95rem; line-height: 1.5;">
                                    {{ post.body.length > 200 ? post.body.substring(0, 200) + '...' : post.body }}
                                </p>
                            </Link>

                            <div class="mt-3 d-flex border-top pt-3">
                                <Link :href="`/posts/${post.id}`" class="text-muted text-decoration-none mr-4">
                                    <span class="mr-1">💬</span> Comment
                                </Link>
                                <Link :href="`/posts/${post.id}`" class="text-primary text-decoration-none">
                                    Read more &rarr;
                                </Link>
                            </div>

                        </div>
                    </div>

                    <div class="text-center pb-5">
                        <button 
                            v-if="nextPageUrl" 
                            @click="loadMore" 
                            class="btn btn-link text-primary font-weight-bold"
                            :disabled="isLoading"
                        >
                            {{ isLoading ? 'Loading...' : 'Show more' }}
                        </button>
                        <p v-else-if="allPosts.length > 0" class="text-muted small">
                            No more posts to show.
                        </p>
                    </div>

                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Remove the heavy animation for a snappier feed feeling */
.card {
    border-radius: 12px;
}
</style>