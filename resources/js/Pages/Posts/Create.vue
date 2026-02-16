<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { useForm, Link } from '@inertiajs/vue3';

defineOptions({ layout: MainLayout });

const form = useForm({
    title: '',
    body: ''
});
</script>

<template>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-8">
                <div class="card shadow-lg border-0">
                    <div class="card-body p-5">
                        <div class="d-flex justify-content-between mb-4">
                            <h2 class="font-weight-bold">New Article</h2>
                            <Link href="/" class="close text-muted">&times;</Link>
                        </div>

                        <form @submit.prevent="form.post('/posts')">
                            <div class="form-group mb-4">
                                <label class="font-weight-bold text-muted small text-uppercase">Title</label>
                                <input v-model="form.title" type="text" class="form-control form-control-lg border-0 bg-light" placeholder="Enter an engaging title...">
                                <div v-if="form.errors.title" class="text-danger small">{{ form.errors.title }}</div>
                            </div>

                            <div class="form-group mb-4">
                                <label class="font-weight-bold text-muted small text-uppercase">Content</label>
                                <textarea v-model="form.body" class="form-control border-0 bg-light" rows="12" placeholder="Tell your story..."></textarea>
                                <div v-if="form.errors.body" class="text-danger small">{{ form.errors.body }}</div>
                            </div>

                            <div class="d-flex justify-content-end">
                                <Link href="/my-posts" class="btn btn-link text-muted mr-2">Cancel</Link>
                                <button type="submit" class="btn btn-success px-4 btn-lg shadow" :disabled="form.processing">
                                    Publish Article
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>