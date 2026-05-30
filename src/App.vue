<template>
  <main class="blog-page">
    <section class="hero section-card">
      <div class="hero__content">
        <p class="eyebrow">Personal Blog Garden</p>
        <h1>tgr123888 的个人博客资料园</h1>
        <p class="hero__intro">
          这里记录编程学习、项目实践、生活灵感与成长笔记。把零散想法整理成资料园，持续沉淀自己的知识地图。
        </p>
        <div class="hero__actions">
          <a href="#posts">浏览文章</a>
          <a href="#profile" class="secondary">了解我</a>
        </div>
      </div>
      <div class="profile-card" id="profile">
        <div class="avatar">T</div>
        <h2>tgr123888</h2>
        <p>Vue 3 学习者 / 个人项目创作者</p>
        <div class="profile-card__stats">
          <span><strong>18</strong>篇笔记</span>
          <span><strong>6</strong>个项目</span>
          <span><strong>365</strong>天成长</span>
        </div>
      </div>
    </section>

    <section class="section-grid">
      <article class="section-card about-card">
        <p class="eyebrow">About</p>
        <h2>关于这个资料园</h2>
        <p>
          这是 tgr123888 的个人数字空间，用于整理前端开发、Vue.js、项目复盘和日常观察。目标是把每一次学习都变成可复用的资料。
        </p>
      </article>

      <article class="section-card skills-card">
        <p class="eyebrow">Skills</p>
        <h2>关注方向</h2>
        <div class="tags">
          <span>Vue 3</span>
          <span>JavaScript</span>
          <span>Vite</span>
          <span>组件设计</span>
          <span>学习笔记</span>
          <span>个人博客</span>
        </div>
      </article>
    </section>

    <section class="section-card posts" id="posts">
      <div class="section-heading">
        <p class="eyebrow">Featured Posts</p>
        <h2>精选文章</h2>
      </div>
      <div class="post-list">
        <article v-for="post in posts" :key="post.title" class="post-card">
          <span>{{ post.category }}</span>
          <h3>{{ post.title }}</h3>
          <p>{{ post.summary }}</p>
          <time>{{ post.date }}</time>
        </article>
      </div>
    </section>

    <section class="section-grid">
      <article class="section-card timeline-card">
        <p class="eyebrow">Timeline</p>
        <h2>成长轨迹</h2>
        <ul>
          <li v-for="item in timeline" :key="item.title">
            <span>{{ item.year }}</span>
            <div>
              <h3>{{ item.title }}</h3>
              <p>{{ item.detail }}</p>
            </div>
          </li>
        </ul>
      </article>

      <article class="section-card contact-card">
        <p class="eyebrow">Contact</p>
        <h2>保持连接</h2>
        <p>欢迎围绕前端学习、个人项目或博客建设交流。</p>
        <a href="mailto:tgr123888@example.com">tgr123888@example.com</a>
      </article>
    </section>
  </main>
</template>

<script setup>
const posts = [
  {
    category: 'Vue.js',
    title: '用 Vue 3 搭建个人博客首页',
    summary: '记录从默认模板到个人资料园页面的结构设计、组件拆分与样式思路。',
    date: '2026-05-30',
  },
  {
    category: '项目复盘',
    title: '如何让小项目持续迭代',
    summary: '把需求拆成可完成的小步骤，用版本记录见证每一次改进。',
    date: '2026-05-28',
  },
  {
    category: '学习笔记',
    title: '前端学习路线整理',
    summary: '围绕 HTML、CSS、JavaScript、Vue 和工程化工具建立知识索引。',
    date: '2026-05-25',
  },
]

const timeline = [
  {
    year: '2026',
    title: '创建个人博客资料园',
    detail: '使用 Vue 3 和 Vite 搭建属于自己的内容展示空间。',
  },
  {
    year: '2025',
    title: '开始系统学习前端',
    detail: '持续练习页面布局、交互效果和组件化开发。',
  },
  {
    year: '未来',
    title: '沉淀更多原创内容',
    detail: '把项目经验、踩坑记录和学习心得整理成文章。',
  },
]
</script>
