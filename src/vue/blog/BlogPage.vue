<template>
    <section class="blog-page">
        <div class="blog-page-container">
            <header class="blog-page-header">
                <RouterLink class="blog-back-link" to="/blog" v-if="selectedPost">
                    <i class="fa fa-arrow-left me-2" aria-hidden="true"/>
                    Tous les articles
                </RouterLink>
                <p class="blog-page-eyebrow">LE BLOG</p>
                <h1 v-if="selectedPost" class="blog-page-title">{{ selectedPost.title }}</h1>
                <div v-if="selectedPost" class="blog-article-meta">
                    <p v-if="selectedPost.description" class="blog-page-description">{{ selectedPost.description }}</p>
                    <time class="blog-date-badge" :datetime="selectedPost.date">{{ formatDate(selectedPost.date) }}</time>
                </div>
                <p v-else class="blog-page-description">
                    Je partage içi mes réflexions, mes découvertes et mes retours d’expérience. Bonne lecture !
                </p>
            </header>

            <p v-if="!selectedPost && !route.params.slug && !posts.length" class="blog-empty">
                Aucun article pour le moment.
            </p>

            <div v-else-if="!selectedPost && route.params.slug" class="blog-empty">
                Cet article n’existe pas.
                <RouterLink to="/blog">Retour aux articles</RouterLink>
            </div>

            <div v-else-if="!selectedPost" class="blog-post-list">
                <article v-for="post in posts" :key="post.slug" class="blog-post-card">
                    <p class="blog-post-date text-end">
                        <time class="blog-date-badge" :datetime="post.date">{{ formatDate(post.date) }}</time>
                    </p>
                    <h2 class="blog-post-title">
                        <RouterLink :to="{name: 'blog', params: {slug: post.slug}}">
                            {{ post.title }}
                        </RouterLink>
                    </h2>
                    <p v-if="post.description" class="blog-post-description">{{ post.description }}</p>
                    <RouterLink
                        class="blog-read-link"
                        :to="{name: 'blog', params: {slug: post.slug}}"
                        :aria-label="`Lire l’article : ${post.title}`"
                    >
                        Lire l’article
                        <i class="fa fa-arrow-right ms-2" aria-hidden="true"/>
                    </RouterLink>
                </article>
            </div>

            <article v-else class="blog-article">
                <div class="blog-markdown" v-html="selectedPost.html"/>
            </article>
        </div>
    </section>
</template>

<script setup>
import {computed} from "vue"
import {useRoute, RouterLink} from "vue-router"
import {marked} from "marked"

const route = useRoute()
const postFiles = import.meta.glob("../../content/blog/*.md", {eager: true, query: "?raw", import: "default"})

const posts = Object.entries(postFiles)
    .map(([path, source]) => parsePost(path, source))
    .sort((first, second) => second.date.localeCompare(first.date))

const selectedPost = computed(() => posts.find(post => post.slug === route.params.slug))

function parsePost(path, source) {
    const slug = path.split("/").pop().replace(/\.md$/, "")
    const frontmatterMatch = source.match(/^---\r?\n([\s\S]*?)\r?\n---\r?\n?/)
    const frontmatter = frontmatterMatch ? frontmatterMatch[1] : ""
    const content = frontmatterMatch ? source.slice(frontmatterMatch[0].length) : source
    const metadata = Object.fromEntries(
        frontmatter.split(/\r?\n/).flatMap(line => {
            const match = line.match(/^([a-zA-Z]+):\s*(.*)$/)
            return match ? [[match[1], match[2].replace(/^["']|["']$/g, "")]] : []
        })
    )

    return {
        slug,
        title: metadata.title || slug,
        date: metadata.date || "",
        description: metadata.description || "",
        html: marked.parse(content)
    }
}

function formatDate(value) {
    if (!value) return ""
    return new Intl.DateTimeFormat("fr-FR", {dateStyle: "long", timeZone: "UTC"}).format(new Date(`${value}T00:00:00Z`))
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

.blog-page {
    min-height: 100vh;
    background-color: $background-color;
}

.blog-page-container {
    width: min(100%, 1100px);
    margin: 0 auto;
    padding: clamp(2rem, 6vw, 5rem);

    @include media-breakpoint-down($navigation-sidebar-breakpoint) {
        padding: 2rem 1.25rem 6rem;
    }
}

.blog-page-header {
    margin-bottom: 2.5rem;
}

.blog-back-link,
.blog-read-link {
    display: inline-block;
    margin-bottom: 1.25rem;
    color: $primary;
    font-family: $custom-subheadings-font-family;
    font-weight: 700;
    text-decoration: none;

    &:hover,
    &:focus {
        color: darken($primary, 10%);
        text-decoration: underline;
    }
}

.blog-page-eyebrow {
    margin-bottom: 0.5rem;
    color: $primary;
    font-family: $custom-subheadings-font-family;
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.12em;
}

.blog-page-title {
    margin-bottom: 0.75rem;
    color: $headings-color;
    font-family: $headings-font-family;
    font-weight: 700;
}

.blog-page-description {
    max-width: 700px;
    margin-bottom: 0;
    color: $text-muted;
    font-style: italic;
}

.blog-article-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}

.blog-article-meta .blog-date-badge {
    flex-shrink: 0;
}

.blog-page-title {
    margin-bottom: 0.75rem;
    color: $headings-color;
    font-family: $headings-font-family;
    font-weight: 700;
}

.blog-post-list {
    display: grid;
    gap: 1rem;
}

.blog-post-card,
.blog-article,
.blog-empty {
    padding: clamp(1.25rem, 3vw, 2rem);
    background: $white;
    border: 1px solid $light-3;
}

.blog-post-date {
    margin-bottom: 0.5rem;
    color: $text-muted;
    font-size: 0.9rem;
}

.blog-date-badge {
    display: inline-block;
    padding: 0.3rem 0.65rem;
    border-radius: 999px;
    background-color: $light-2;
    color: $text-muted;
    font-size: 0.85rem;
}

.blog-post-title {
    margin-bottom: 0.5rem;
    font-family: $headings-font-family;
    font-weight: 700;

    a {
        color: $headings-color;
        text-decoration: none;

        &:hover,
        &:focus {
            color: $primary;
            text-decoration: underline;
        }
    }
}

.blog-post-description {
    margin-bottom: 1rem;
    color: $text-muted;
    font-style: italic;
}

.blog-read-link {
    margin-bottom: 0;
}

.blog-markdown {
    color: $text-normal;
    line-height: 1.8;
    overflow-wrap: anywhere;

    :deep(h2),
    :deep(h3),
    :deep(h4) {
        margin-top: 2rem;
        margin-bottom: 0.75rem;
        color: $headings-color;
        font-family: $headings-font-family;
        font-weight: 700;
    }

    :deep(a) {
        color: $primary;
    }

    :deep(img) {
        max-width: 100%;
        height: auto;
    }

    :deep(pre) {
        padding: 1rem;
        overflow-x: auto;
        background: $light-1;
    }

    :deep(blockquote) {
        padding-left: 1rem;
        border-left: 3px solid $primary;
        color: $text-muted;
    }
}
</style>
