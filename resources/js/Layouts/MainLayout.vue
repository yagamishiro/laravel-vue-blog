<script setup>
import { Link, usePage } from '@inertiajs/vue3';
import { computed, ref, watch } from 'vue';

const page = usePage();
const user = computed(() => page.props.auth?.user);
const flashSuccess = computed(() => page.props.flash?.success);
const showMessage = ref(false);

watch(flashSuccess, (newMessage) => {
    if (newMessage) {
        showMessage.value = true;
        setTimeout(() => {
            showMessage.value = false;
        }, 3000);
    }
}, { immediate: true });

const showDropdown = ref(false);
</script>

<template>
    <div class="app-wrapper">
        <nav class="navbar navbar-expand-lg navbar-light bg-white fixed-top shadow-sm">
            <div class="container">
                <Link class="navbar-brand font-weight-bold text-primary" href="/">
                    <span style="letter-spacing: -1px; font-size: 1.5rem;">Blog<span class="text-dark">App</span>.</span>
                </Link>
                
                <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav">
                    <span class="navbar-toggler-icon"></span>
                </button>

                <div class="collapse navbar-collapse" id="navbarNav">
                    <ul class="navbar-nav ml-auto align-items-center">
                        <li class="nav-item">
                            <Link class="nav-link text-dark font-weight-bold mx-2" href="/">Home</Link>
                        </li>
                        
                        <template v-if="user">
                            <li class="nav-item">
                                <Link class="nav-link text-dark mx-2" href="/my-posts">My Posts</Link>
                            </li>
                            <li class="nav-item dropdown ml-2">
                                <a class="nav-link dropdown-toggle btn btn-light rounded-pill px-3" href="#" id="userDropdown" role="button" data-toggle="dropdown">
                                    {{ user.name }}
                                </a>
                                <div class="dropdown-menu dropdown-menu-right border-0 shadow mt-2">
                                    <Link class="dropdown-item" href="/profile">Profile Settings</Link>
                                    <div class="dropdown-divider"></div>
                                    <Link class="dropdown-item text-danger" href="/logout" method="post" as="button">Logout</Link>
                                </div>
                            </li>
                        </template>

                        <template v-else>
                            <li class="nav-item">
                                <Link class="nav-link" href="/login">Login</Link>
                            </li>
                            <li class="nav-item pl-2">
                                <Link class="btn btn-primary rounded-pill px-4" href="/register">Get Started</Link>
                            </li>
                        </template>
                    </ul>
                </div>
            </div>
        </nav>

        <!-- Main Content Area -->
        <main class="main-content">
            <div v-if="flashSuccess && showMessage" class="container mt-4">
                <div class="alert alert-success alert-dismissible fade show shadow-sm border-0 rounded-lg">
                    <div class="d-flex align-items-center">
                        <span class="mr-2">✅</span>
                        <span class="ml-2">{{ flashSuccess }}</span>
                    </div>

                    <button type="button" class="close" @click="showMessage = false">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
            </div>
            
            <slot />
        </main>

        <footer class="bg-white py-4 mt-auto border-top">
            <div class="container text-center text-muted">
                <small>&copy; 2024 BlogApp. Built with Laravel & Vue.</small>
            </div>
        </footer>
    </div>
</template>

<style>
/* Global Design Polish */
body {
    background-color: #f8f9fa;
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    color: #4a5568;
}
.app-wrapper {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}
.main-content {
    flex: 1;
    padding-top: 80px; /* Space for fixed navbar */
    padding-bottom: 60px;
}
/* Smooth Transitions for cards */
.card {
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    border: none;
    border-radius: 12px;
}
.card:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.08) !important;
}
.btn {
    font-weight: 600;
    padding: 10px 20px;
    border-radius: 8px;
    transition: all 0.2s;
}
</style>
