<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { Link, router } from '@inertiajs/vue3';

defineOptions({ layout: MainLayout });
defineProps({ posts: Array });

const deletePost = (id) => {
    if(confirm('Are you sure you want to delete this post?')) {
        router.delete(`/posts/${id}`);
    }
};
</script>

<template>
    <div class="container">
        <div class="d-flex justify-content-between align-items-center mb-5">
            <div>
                <h1 class="h2 font-weight-bold text-dark">My Dashboard</h1>
                <p class="text-muted">Manage your stories and ideas.</p>
            </div>
            <Link href="/posts/create" class="btn btn-success shadow-sm">
                + Write New Post
            </Link>
        </div>

        <div v-if="posts.length === 0" class="text-center py-5 bg-white rounded shadow-sm">
            <h4 class="text-muted">You haven't written anything yet.</h4>
            <Link href="/posts/create" class="btn btn-primary mt-3">Start Writing</Link>
        </div>

        <div class="row">
            <div class="col-12">
                <div class="list-group shadow-sm border-0 rounded-lg overflow-hidden">
                    <div v-for="post in posts" :key="post.id" class="list-group-item list-group-item-action p-4 border-left-0 border-right-0 border-top-0">
                        <div class="d-flex w-100 justify-content-between align-items-center">
                            <div>
                                <h5 class="mb-1 font-weight-bold text-dark">{{ post.title }}</h5>
                                <small class="text-muted">Published on {{ new Date(post.created_at).toLocaleDateString() }}</small>
                            </div>
                            <div class="d-flex align-items-center">
                                <Link :href="`/posts/${post.id}`" class="btn btn-sm btn-light text-muted mr-2">View</Link>
                                <Link :href="`/posts/${post.id}/edit`" class="btn btn-sm btn-outline-primary mr-2">Edit</Link>
                                <button @click="deletePost(post.id)" class="btn btn-sm btn-outline-danger">Delete</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>