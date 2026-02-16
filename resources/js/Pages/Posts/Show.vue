<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { useForm, Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

defineOptions({ layout: MainLayout });

const props = defineProps({
    post: Object
});

const page = usePage();
const user = computed(() => page.props.auth.user);

const form = useForm({
    body: '',
    post_id: props.post.id
});

const submitComment = () => {
    form.post('/comments', {
        onSuccess: () => form.reset(),
        preserveScroll: true
    });
};

const getAvatarColor = (name) => {
    const colors = ['bg-primary', 'bg-success', 'bg-danger', 'bg-warning', 'bg-info', 'bg-secondary'];
    return colors[name.charCodeAt(0) % colors.length];
};
</script>

<template>
    <div class="container pb-5">
        <div class="row justify-content-center">
            <div class="col-lg-8">

                <Link href="/" class="text-muted text-decoration-none mb-4 d-inline-block">
                    &larr; Back to Feed
                </Link>

                <article class="card border-0 shadow-lg mb-5 overflow-hidden">
                    <div class="card-body p-5">
                        <h1 class="display-4 font-weight-bold mb-4" style="font-size: 2.5rem; letter-spacing: -1px;">
                            {{ post.title }}
                        </h1>
                        
                        <div class="d-flex align-items-center mb-4 border-bottom pb-4">
                             <div class="rounded-circle text-white d-flex align-items-center justify-content-center mr-3" 
                                 :class="getAvatarColor(post.user.name)"
                                 style="width: 48px; height: 48px; font-weight: bold; font-size: 1.2rem;">
                                {{ post.user.name.charAt(0).toUpperCase() }}
                            </div>
                            <div>
                                <div class="font-weight-bold text-dark">{{ post.user.name }}</div>
                                <div class="text-muted small">
                                    Published on {{ new Date(post.created_at).toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' }) }}
                                </div>
                            </div>
                        </div>

                        <div class="article-content text-dark" style="font-size: 1.15rem; line-height: 1.8; color: #2d3748;">
                            <p style="white-space: pre-wrap;">{{ post.body }}</p>
                        </div>
                    </div>
                </article>

                <div class="bg-white rounded-lg shadow-sm p-4 p-md-5">
                    <h3 class="font-weight-bold mb-4">Discussion ({{ post.comments.length }})</h3>

                    <div v-if="user" class="mb-5">
                        <div class="d-flex align-items-start">
                             <div class="rounded-circle bg-light text-secondary d-flex align-items-center justify-content-center mr-3 mt-1" 
                                 style="width: 32px; height: 32px; font-weight: bold;">
                                {{ user.name.charAt(0).toUpperCase() }}
                            </div>
                            <div class="w-100">
                                <textarea 
                                    v-model="form.body" 
                                    class="form-control bg-light border-0 p-3" 
                                    rows="3" 
                                    placeholder="What are your thoughts?"
                                    style="resize: none;"
                                ></textarea>
                                <div class="text-right mt-2">
                                    <button 
                                        @click="submitComment" 
                                        :disabled="form.processing || !form.body"
                                        class="btn btn-primary rounded-pill px-4"
                                    >
                                        Post Comment
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div v-else class="alert alert-light text-center mb-5 border">
                        Please <Link href="/login" class="font-weight-bold">login</Link> to join the discussion.
                    </div>

                    <div v-if="post.comments.length > 0">
                        <div v-for="comment in post.comments" :key="comment.id" class="media mb-4 animate-fade">
                            <div class="rounded-circle text-white d-flex align-items-center justify-content-center mr-3" 
                                 :class="getAvatarColor(comment.user.name)"
                                 style="width: 38px; height: 38px; font-weight: bold; font-size: 0.9rem;">
                                {{ comment.user.name.charAt(0).toUpperCase() }}
                            </div>
                            <div class="media-body">
                                <div class="bg-light rounded p-3">
                                    <div class="d-flex justify-content-between align-items-center mb-1">
                                        <h6 class="mt-0 font-weight-bold mb-0">{{ comment.user.name }}</h6>
                                        <small class="text-muted">{{ new Date(comment.created_at).toLocaleDateString() }}</small>
                                    </div>
                                    <p class="mb-0 text-dark">{{ comment.body }}</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div v-else class="text-center text-muted py-3">
                        No comments yet. Be the first to share your thoughts!
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>

<style scoped>
.article-content {
    font-family: 'Georgia', serif; /* Serif fonts are better for long reading */
}
.animate-fade {
    animation: fadeIn 0.5s ease-in;
}
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
</style>