<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { useForm, usePage } from '@inertiajs/vue3';

defineOptions({ layout: MainLayout });
const user = usePage().props.auth.user;

const form = useForm({
    name: user.name,
    email: user.email,
    password: '',
});

const submit = () => {
    form.put('/profile', {
        onSuccess: () => form.reset('password'),
    });
};
</script>

<template>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="card shadow border-0">
                    <div class="card-body p-4">
                        <h3 class="mb-4 font-weight-bold">Account Settings</h3>
                        
                        <form @submit.prevent="submit">
                            <div class="form-group">
                                <label>Name</label>
                                <input v-model="form.name" type="text" class="form-control">
                                <div v-if="form.errors.name" class="text-danger small">{{ form.errors.name }}</div>
                            </div>

                            <div class="form-group">
                                <label>Email</label>
                                <input v-model="form.email" type="email" class="form-control">
                                <div v-if="form.errors.email" class="text-danger small">{{ form.errors.email }}</div>
                            </div>

                            <hr>
                            
                            <div class="form-group">
                                <label>New Password <span class="text-muted small">(Leave blank to keep current)</span></label>
                                <input v-model="form.password" type="password" class="form-control">
                            </div>

                            <button class="btn btn-primary btn-block mt-4" :disabled="form.processing">Update Profile</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>