<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { Link } from '@inertiajs/vue3';

defineOptions({ layout: MainLayout });

const props = defineProps({
    user: Object,
    stats: Object
});

const getAvatarColor = (name) => {
    const colors = ['bg-primary', 'bg-success', 'bg-danger', 'bg-warning', 'bg-info', 'bg-secondary'];
    return colors[name.charCodeAt(0) % colors.length];
};
</script>

<template>
    <div class="container py-5">
        <div class="row justify-content-center">
            <div class="col-md-8 col-lg-6">

                <div class="card border-0 shadow-lg overflow-hidden rounded-lg">

                    <div class="bg-primary" style="height: 120px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"></div>

                    <div class="card-body p-0 text-center">
                        <div class="d-flex justify-content-center" style="margin-top: -50px;">
                            <div class="rounded-circle text-white d-flex align-items-center justify-content-center shadow border border-white" 
                                 :class="getAvatarColor(user.name)"
                                 style="width: 100px; height: 100px; font-size: 2.5rem; font-weight: bold; border-width: 4px !important;">
                                {{ user.name.charAt(0).toUpperCase() }}
                            </div>
                        </div>

                        <div class="mt-3 px-4">
                            <h3 class="font-weight-bold mb-0 text-dark">{{ user.name }}</h3>
                            <p class="text-muted">{{ user.email }}</p>
                            <small class="text-uppercase text-muted font-weight-bold" style="font-size: 0.7rem; letter-spacing: 1px;">
                                Member since {{ new Date(user.created_at).toLocaleDateString() }}
                            </small>
                        </div>

                        <div class="row mt-4 mb-4 border-top border-bottom mx-0">
                            <div class="col-6 py-3 border-right">
                                <h4 class="font-weight-bold text-dark mb-0">{{ stats.posts_count }}</h4>
                                <small class="text-muted text-uppercase font-weight-bold">Posts Published</small>
                            </div>
                            <div class="col-6 py-3">
                                <h4 class="font-weight-bold text-dark mb-0">{{ stats.comments_count }}</h4>
                                <small class="text-muted text-uppercase font-weight-bold">Comments Made</small>
                            </div>
                        </div>

                        <div class="px-4 pb-4">
                            <Link href="/profile/edit" class="btn btn-outline-primary btn-block rounded-pill font-weight-bold">
                                Edit Profile Information
                            </Link>
                            
                            <Link href="/my-posts" class="btn btn-link text-muted mt-2">
                                Manage My Posts &rarr;
                            </Link>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>

<style scoped>
/* Card Hover Effect */
.card {
    transition: transform 0.2s;
}
</style>