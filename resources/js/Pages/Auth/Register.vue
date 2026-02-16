<script setup>
import { useForm, Link } from '@inertiajs/vue3';

const form = useForm({
    name: '',
    email: '',
    password: '',
    password_confirmation: '',
});

const submit = () => {
    form.post('/register', {
        onFinish: () => form.reset('password', 'password_confirmation'),
    });
};
</script>

<template>
    <div class="min-vh-100 bg-light d-flex align-items-center justify-content-center py-5">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-md-6 col-lg-5">

                    <div class="text-center mb-4">
                        <Link href="/" class="text-decoration-none">
                            <h2 class="font-weight-bold text-primary" style="letter-spacing: -1px;">
                                Blog<span class="text-dark">App</span>.
                            </h2>
                        </Link>
                    </div>

                    <div class="card shadow-lg border-0 rounded-lg overflow-hidden">
                        <div class="card-body p-5">
                            <div class="text-center mb-4">
                                <h4 class="font-weight-bold text-dark">Join the Community</h4>
                                <p class="text-muted small">Create your account to start writing.</p>
                            </div>

                            <form @submit.prevent="submit">
                                <div class="form-group mb-3">
                                    <label class="small text-muted font-weight-bold">FULL NAME</label>
                                    <input v-model="form.name" type="text" class="form-control bg-light border-0" placeholder="John Doe">
                                    <div v-if="form.errors.name" class="text-danger small mt-1">{{ form.errors.name }}</div>
                                </div>

                                <div class="form-group mb-3">
                                    <label class="small text-muted font-weight-bold">EMAIL</label>
                                    <input v-model="form.email" type="email" class="form-control bg-light border-0" placeholder="name@example.com">
                                    <div v-if="form.errors.email" class="text-danger small mt-1">{{ form.errors.email }}</div>
                                </div>

                                <div class="form-group mb-3">
                                    <label class="small text-muted font-weight-bold">PASSWORD</label>
                                    <input v-model="form.password" type="password" class="form-control bg-light border-0" placeholder="••••••••">
                                    <div v-if="form.errors.password" class="text-danger small mt-1">{{ form.errors.password }}</div>
                                </div>

                                <div class="form-group mb-4">
                                    <label class="small text-muted font-weight-bold">CONFIRM PASSWORD</label>
                                    <input v-model="form.password_confirmation" type="password" class="form-control bg-light border-0" placeholder="••••••••">
                                </div>

                                <button type="submit" class="btn btn-primary btn-block btn-lg shadow-sm font-weight-bold" :disabled="form.processing">
                                    Get Started
                                </button>
                            </form>
                        </div>
                        <div class="card-footer bg-white text-center py-3 border-top-0">
                            <small class="text-muted">Already have an account?</small>
                            <Link href="/login" class="font-weight-bold ml-1 text-primary">Log in</Link>
                        </div>
                    </div>

                    <div class="text-center mt-4">
                        <Link href="/" class="text-muted small">&larr; Back to Home</Link>
                    </div>

                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.min-vh-100 { min-height: 100vh; }
.form-control { height: 45px; }
</style>