<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { useForm, Link } from '@inertiajs/vue3';

defineOptions({ layout: MainLayout });

const props = defineProps({
    post: Object
});

const form = useForm({
    title: props.post.title,
    body: props.post.body
});

const submit = () => {
    form.put(`/posts/${props.post.id}`);
};
</script>

<template>
    <div class="container py-4">
        <div class="row justify-content-center">
            <div class="col-lg-8">

                <div class="card shadow-lg border-0 rounded-lg">
                    <div class="card-body p-5">

                        <div class="d-flex justify-content-between align-items-center mb-4">
                            <div>
                                <h2 class="font-weight-bold text-dark mb-1">Edit Article</h2>
                                <p class="text-muted small">Make changes to your story.</p>
                            </div>
                            <Link href="/my-posts" class="btn btn-light rounded-circle shadow-sm" style="width: 40px; height: 40px; display: flex; align-items: center; justify-content: center;">
                                &times;
                            </Link>
                        </div>

                        <form @submit.prevent="submit">

                            <div class="form-group mb-4">
                                <label class="font-weight-bold text-muted small text-uppercase">Title</label>
                                <input 
                                    v-model="form.title" 
                                    type="text" 
                                    class="form-control form-control-lg border-0 bg-light" 
                                    placeholder="Enter an engaging title..."
                                >
                                <div v-if="form.errors.title" class="text-danger small mt-1">
                                    {{ form.errors.title }}
                                </div>
                            </div>

                            <div class="form-group mb-4">
                                <label class="font-weight-bold text-muted small text-uppercase">Content</label>
                                <textarea 
                                    v-model="form.body" 
                                    class="form-control border-0 bg-light" 
                                    rows="12" 
                                    placeholder="Tell your story..."
                                    style="resize: none;"
                                ></textarea>
                                <div v-if="form.errors.body" class="text-danger small mt-1">
                                    {{ form.errors.body }}
                                </div>
                            </div>

                            <div class="d-flex justify-content-end align-items-center">
                                <Link href="/my-posts" class="text-muted mr-4 text-decoration-none">Cancel</Link>
                                
                                <button 
                                    type="submit" 
                                    class="btn btn-primary btn-lg px-5 rounded-pill shadow-sm font-weight-bold" 
                                    :disabled="form.processing"
                                >
                                    <span v-if="form.processing">Saving...</span>
                                    <span v-else>Update Post</span>
                                </button>
                            </div>

                        </form>
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>

<style scoped>
/* Modern Input Styling */
.form-control:focus {
    background-color: #fff !important;
    box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.15); /* Soft blue glow */
    color: #2d3748;
}

/* Smooth transition for the close button */
.btn-light {
    transition: all 0.2s;
}
.btn-light:hover {
    background-color: #e2e8f0;
    transform: rotate(90deg);
}
</style>