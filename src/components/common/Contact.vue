<template>
    <section class="container min-vh-75" id="contact">
        <div class="row p-5 gy-5 mb-5">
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
                <form class="d-grid gap-3">
                    <div class="mb-3">
                        <label for="name" class="form-label">Name</label>
                        <input type="name" class="form-control" id="name" placeholder="Enter full name">
                    </div>
                    <div class="mb-3">
                        <label for="email" class="form-label">Email address</label>
                        <input type="email" class="form-control" id="email" placeholder="Enter valid email">
                    </div>
                    <div class="mb-3">
                        <label for="message" class="form-label">Example textarea</label>
                        <textarea class="form-control" id="message" rows="6"
                            placeholder="Type in your message"></textarea>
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
                        <button type="submit" class="btn ms-auto px-4 text-white border" data-bs-toggle="modal"
                            data-bs-target="#exampleModal">Submit</button>
                    </div>
                </form>
            </div>
        </div>
    </section>
</template>