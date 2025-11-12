<script setup>
import { Notyf } from 'notyf';
import 'notyf/notyf.min.css';
import { onBeforeUnmount, onMounted, ref } from 'vue';


const notyf = new Notyf();

const WEB3FORMS_ACCESS_KEY = "e9826933-3877-4f36-843c-bc514c2a708f";

const subject = "New message from Portfolio Contact Form";

const name = ref('');
const email = ref('');
const message = ref('');

const isLoading = ref(false);

const submitForm = async () => {

    if (!recaptchaToken.value) {
        notyf.error("Pleasse verify that you are not a robot.")
        return
    }

    isLoading.value = true;

    try {
        const response = await fetch("https://api.web3forms.com/submit", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                Accept: "application/json",
            },
            body: JSON.stringify({
                access_key: WEB3FORMS_ACCESS_KEY,
                subject: subject,
                name: name.value,
                email: email.value,
                message: message.value,
            }),
        });
        const result = await response.json();
        if (result.success) {
            console.log(result);

            name.value = '';
            email.value = '';
            message.value = '';
            notyf.success("Message Sent!");
        }
    } catch (error) {
        console.error(result)
        notyf.error("Failed to send message");

    } finally {
        isLoading.value = false;
        resetRecaptcha();
    }
}

const SITE_KEY = '6LfvAAosAAAAAFLLHuWPZr_YVZoP56TiZNPC48VS';
const recaptchaContainer = ref(null);
const recaptchaWidgetId = ref(null);
const recaptchaToken = ref('');

function onRecaptchaSuccess(token) {
    recaptchaToken.value = token;
}

function onRecaptchaExpired() {
    recaptchaToken.value = '';
}

function renderRecaptcha() {
    if (!window.grecaptcha) {
        console.error('recaptcha not loaded')
        return
    }

    recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
        sitekey: SITE_KEY,
        size: 'normal',
        callback: onRecaptchaSuccess,
        'expired-callback': onRecaptchaExpired
    })
}

function resetRecaptcha() {
    if (recaptchaWidgetId.value !== null) {
        window.grecaptcha.reset(recaptchaWidgetId.value)
        recaptchaToken.value = '';
    }
}

let interval = null;

onMounted(() => {
    interval = setInterval(() => {
        if (window.grecaptcha && window.grecaptcha.render) {
            renderRecaptcha();
            clearInterval(interval);
        }
    }, 100);
});

onBeforeUnmount(() => {
    clearInterval(interval);
});

</script>

<template>
    <section class="container min-vh-75" id="contact">
        <div class="row p-2 p-sm-5  gy-5 mb-5">
            <h1 id="section-title" class="text-center">Contact</h1>
            <p id="section-text" class="text-center mt-0">
                Reach out and let's build something amazing together.
            </p>
            <div class="d-none d-md-block col-md-6">
                <iframe class="w-100 h-100"
                    src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3861.0920324094727!2d120.99194517587429!3d14.593831377240873!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3397c9f0eaaaaaab%3A0x5c42f0e62292b4b4!2sMalaca%C3%B1ang%20Palace!5e0!3m2!1sen!2sph!4v1759280852486!5m2!1sen!2sph"
                    allowfullscreen loading="lazy" referrerpolicy="no-referrer-when-downgrade">
                </iframe>
            </div>
            <div class="col-md-5 mx-auto">
                <form class="d-grid gap-3" @submit.prevent="submitForm">
                    <div class="mb-3">
                        <label for="name" class="form-label">Name</label>
                        <input type="name" class="form-control" id="name" placeholder="Enter full name" v-model="name"
                            required>
                    </div>
                    <div class="mb-3">
                        <label for="email" class="form-label">Email address</label>
                        <input type="email" class="form-control" id="email" placeholder="Enter valid email"
                            v-model="email" required>
                    </div>
                    <div class="mb-3">
                        <label for="message" class="form-label">Message</label>
                        <textarea class="form-control" id="message" rows="6" placeholder="Type in your message"
                            v-model="message" required></textarea>
                    </div>
                    <div class="d-flex justify-content-end mt-2 mb-2">
                        <div ref="recaptchaContainer"></div>
                    </div>
                    <div class="d-flex align-items-center">
                        <div class="d-flex gap-3">
                            <a href="https://x.com" target="_blank">
                                <i class="bi bi-gitlab text-white fs-5"></i>
                            </a>
                            <a href="https://linkedin.com" target="_blank">
                                <i class="bi bi-github text-white fs-5"></i>
                            </a>
                            <a href="https://github.com">
                                <i class="bi bi-linkedin text-white fs-5"></i>
                            </a>
                        </div>
                        <button type="submit" class="btn ms-auto px-4 text-white border" :disabled="isLoading">
                            {{ isLoading ? 'Sending..' : 'Submit' }}
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </section>
</template>