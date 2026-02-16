<script setup>
import { useForm, Link } from '@inertiajs/vue3';

const form = useForm({
    email: '',
    password: '',
});

const submit = () => {
    form.post('/login');
};
</script>

<template>
    <div class="min-vh-100 bg-light d-flex align-items-center justify-content-center">
        
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-md-5">

                    <div class="text-center mb-4">
                        <Link href="/" class="text-decoration-none">
                            <h2 class="font-weight-bold text-primary" style="letter-spacing: -1px;">
                                Blog<span class="text-dark">App</span>.
                            </h2>
                        </Link>
                    </div>

                    <div class="card shadow-lg border-0 p-4 rounded-lg">
                        <div class="card-body">
                            <h4 class="text-center font-weight-bold mb-4 text-dark">Welcome Back</h4>
                            
                            <form @submit.prevent="submit">
                                <div class="form-group">
                                    <label class="text-uppercase small font-weight-bold text-muted">Email</label>
                                    <input v-model="form.email" type="email" class="form-control bg-light border-0" style="height: 50px;" placeholder="name@example.com">
                                    <div v-if="form.errors.email" class="text-danger small mt-1">{{ form.errors.email }}</div>
                                </div>
                                
                                <div class="form-group">
                                    <label class="text-uppercase small font-weight-bold text-muted">Password</label>
                                    <input v-model="form.password" type="password" class="form-control bg-light border-0" style="height: 50px;" placeholder="••••••••">
                                </div>

                                <button type="submit" class="btn btn-primary btn-block btn-lg mt-4 shadow-sm font-weight-bold" :disabled="form.processing">
                                    Sign In
                                </button>
                            </form>
                            
                            <div class="text-center mt-4">
                                <p class="text-muted mb-0">Don't have an account?</p>
                                <Link href="/register" class="font-weight-bold text-primary">Create an account</Link>
                            </div>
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
/* Ensure the page takes full height */
.min-vh-100 {
    min-height: 100vh;
}
</style>