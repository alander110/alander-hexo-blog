---
title: 友链
date: 2025-12-21 21:28:24
layout: page
banner:
  title: 友链
  subtitle: Friends & Links
---

<style>
/* 友链页面专属样式 - 星际穿越主题 */
:root {
  --space-dark: #0a0e27;
  --nebula-purple: #6b4c9a;
  --starlight: #f0e6ff;
  --cosmic-blue: #1a237e;
  --supernova: #ff6b6b;
  --galaxy-teal: #00d9ff;
}

.friends-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 60px 20px;
}

/* 星空背景 */
.friends-container::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(1px 1px at 10% 10%, var(--starlight) 1px, transparent 0),
    radial-gradient(2px 2px at 20% 30%, rgba(255,255,255,0.8) 1px, transparent 0),
    radial-gradient(1px 1px at 30% 70%, var(--starlight) 1px, transparent 0),
    radial-gradient(2px 2px at 40% 50%, rgba(255,255,255,0.6) 1px, transparent 0),
    radial-gradient(1px 1px at 50% 80%, var(--starlight) 1px, transparent 0),
    radial-gradient(2px 2px at 60% 20%, rgba(255,255,255,0.7) 1px, transparent 0),
    radial-gradient(1px 1px at 70% 60%, var(--starlight) 1px, transparent 0),
    radial-gradient(2px 2px at 80% 40%, rgba(255,255,255,0.9) 1px, transparent 0),
    radial-gradient(1px 1px at 90% 90%, var(--starlight) 1px, transparent 0);
  background-size: 200px 200px;
  background-color: var(--space-dark);
  z-index: -2;
  animation: twinkle 8s ease-in-out infinite;
}

@keyframes twinkle {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

/* 星云效果 */
.friends-container::after {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(ellipse at 20% 80%, rgba(107, 76, 154, 0.3) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 20%, rgba(0, 217, 255, 0.2) 0%, transparent 50%),
    radial-gradient(ellipse at 50% 50%, rgba(26, 35, 126, 0.4) 0%, transparent 70%);
  z-index: -1;
  animation: nebula 20s ease-in-out infinite;
}

@keyframes nebula {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

/* 标题样式 */
.section-title {
  text-align: center;
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 10px;
  background: linear-gradient(135deg, var(--starlight) 0%, var(--galaxy-teal) 50%, var(--supernova) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 40px rgba(0, 217, 255, 0.3);
  letter-spacing: 2px;
}

.section-subtitle {
  text-align: center;
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.1rem;
  margin-bottom: 60px;
  font-weight: 300;
}

/* 分类标题 */
.category-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin: 50px 0 30px;
}

.category-icon {
  font-size: 2rem;
  filter: drop-shadow(0 0 10px var(--galaxy-teal));
}

.category-title {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--starlight);
  position: relative;
}

.category-title::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, var(--galaxy-teal), transparent);
  border-radius: 2px;
}

/* 友链卡片网格 */
.friends-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 25px;
}

/* 友链卡片 */
.friend-card {
  position: relative;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 25px;
  backdrop-filter: blur(10px);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  overflow: hidden;
  cursor: pointer;
  text-decoration: none;
  display: block;
}

.friend-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s;
}

.friend-card:hover::before {
  left: 100%;
}

.friend-card:hover {
  transform: translateY(-8px) scale(1.02);
  border-color: var(--galaxy-teal);
  box-shadow: 
    0 20px 40px rgba(0, 217, 255, 0.2),
    0 0 60px rgba(0, 217, 255, 0.1),
    inset 0 0 20px rgba(0, 217, 255, 0.05);
}

/* 卡片内容 */
.friend-avatar {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid var(--nebula-purple);
  box-shadow: 0 0 20px rgba(107, 76, 154, 0.4);
  margin-bottom: 15px;
  transition: transform 0.3s;
}

.friend-card:hover .friend-avatar {
  transform: rotate(360deg);
  border-color: var(--galaxy-teal);
}

.friend-name {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--starlight);
  margin-bottom: 8px;
}

.friend-desc {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.6;
  margin-bottom: 15px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.friend-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.friend-tag {
  font-size: 0.75rem;
  padding: 4px 12px;
  background: rgba(107, 76, 154, 0.3);
  color: var(--starlight);
  border-radius: 20px;
  border: 1px solid rgba(107, 76, 154, 0.5);
  transition: all 0.3s;
}

.friend-card:hover .friend-tag {
  background: rgba(0, 217, 255, 0.2);
  border-color: var(--galaxy-teal);
}

/* 添加友链区域 */
.add-friend-section {
  margin-top: 80px;
  padding: 50px;
  background: rgba(255, 255, 255, 0.02);
  border: 2px dashed rgba(107, 76, 154, 0.5);
  border-radius: 25px;
  text-align: center;
  backdrop-filter: blur(10px);
  transition: all 0.3s;
}

.add-friend-section:hover {
  border-color: var(--galaxy-teal);
  background: rgba(0, 217, 255, 0.05);
}

.add-friend-title {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--starlight);
  margin-bottom: 15px;
}

.add-friend-desc {
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 25px;
  line-height: 1.8;
}

.contact-btn {
  display: inline-block;
  padding: 15px 40px;
  background: linear-gradient(135deg, var(--nebula-purple), var(--cosmic-blue));
  color: var(--starlight);
  text-decoration: none;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1rem;
  transition: all 0.3s;
  box-shadow: 0 10px 30px rgba(107, 76, 154, 0.3);
}

.contact-btn:hover {
  transform: translateY(-3px);
  box-shadow: 
    0 15px 40px rgba(107, 76, 154, 0.4),
    0 0 60px rgba(0, 217, 255, 0.2);
}

/* 响应式 */
@media (max-width: 768px) {
  .friends-container {
    padding: 40px 15px;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .friends-grid {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="friends-container">
  <h1 class="section-title">🌌 星际友链</h1>
  <p class="section-subtitle">穿越星海的伙伴们 · Friends Across the Galaxy</p>

  <!-- 技术博客 -->
  <div class="category-header">
    <span class="category-icon">💻</span>
    <h2 class="category-title">技术博客</h2>
  </div>
  
  <div class="friends-grid">
    <a href="https://hexo.io/" target="_blank" class="friend-card">
      <img src="https://hexo.io/images/logo.svg" alt="Hexo" class="friend-avatar" style="background: #fff; padding: 10px;">
      <h3 class="friend-name">Hexo Official</h3>
      <p class="friend-desc">快速、简洁且强大的博客框架，静态网站生成的优雅之选</p>
      <div class="friend-tags">
        <span class="friend-tag">博客框架</span>
        <span class="friend-tag">Node.js</span>
        <span class="friend-tag">开源</span>
      </div>
    </a>

    <a href="https://butterfly.js.org/" target="_blank" class="friend-card">
      <img src="https://butterfly.js.org/img/butterfly.png" alt="Butterfly" class="friend-avatar">
      <h3 class="friend-name">Butterfly Theme</h3>
      <p class="friend-desc">Hexo 最美主题之一，简洁优雅，功能丰富</p>
      <div class="friend-tags">
        <span class="friend-tag">Hexo 主题</span>
        <span class="friend-tag">UI 设计</span>
        <span class="friend-tag">前端</span>
      </div>
    </a>

    <a href="https://github.com/" target="_blank" class="friend-card">
      <img src="https://github.com/github.png" alt="GitHub" class="friend-avatar">
      <h3 class="friend-name">GitHub</h3>
      <p class="friend-desc">全球最大的代码托管平台，开发者的家园</p>
      <div class="friend-tags">
        <span class="friend-tag">代码托管</span>
        <span class="friend-tag">开源</span>
        <span class="friend-tag">协作</span>
      </div>
    </a>

    <a href="https://juejin.cn/" target="_blank" class="friend-card">
      <img src="https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/static/favicons/apple-touch-icon-180x180.png" alt="掘金" class="friend-avatar">
      <h3 class="friend-name">稀土掘金</h3>
      <p class="friend-desc">帮助开发者成长的社区，分享技术，共同成长</p>
      <div class="friend-tags">
        <span class="friend-tag">技术社区</span>
        <span class="friend-tag">前端</span>
        <span class="friend-tag">后端</span>
      </div>
    </a>
  </div>

  <!-- 设计资源 -->
  <div class="category-header">
    <span class="category-icon">🎨</span>
    <h2 class="category-title">设计资源</h2>
  </div>
  
  <div class="friends-grid">
    <a href="https://dribbble.com/" target="_blank" class="friend-card">
      <img src="https://cdn.dribbble.com/assets/dribbble-ball-192-23ecb7fb90ad03dc708298407345db6c47cab780e2f47f891083973b179452ba.png" alt="Dribbble" class="friend-avatar">
      <h3 class="friend-name">Dribbble</h3>
      <p class="friend-desc">全球设计师的作品分享平台，灵感源泉</p>
      <div class="friend-tags">
        <span class="friend-tag">设计</span>
        <span class="friend-tag">灵感</span>
        <span class="friend-tag">UI/UX</span>
      </div>
    </a>

    <a href="https://www.figma.com/" target="_blank" class="friend-card">
      <img src="https://static.figma.com/app/icon/1/figma-256.png" alt="Figma" class="friend-avatar">
      <h3 class="friend-name">Figma</h3>
      <p class="friend-desc">在线协作设计工具，界面设计的未来</p>
      <div class="friend-tags">
        <span class="friend-tag">设计工具</span>
        <span class="friend-tag">协作</span>
        <span class="friend-tag">原型</span>
      </div>
    </a>
  </div>

  <!-- 学习平台 -->
  <div class="category-header">
    <span class="category-icon">📚</span>
    <h2 class="category-title">学习平台</h2>
  </div>
  
  <div class="friends-grid">
    <a href="https://www.freecodecamp.org/" target="_blank" class="friend-card">
      <img src="https://www.freecodecamp.org/icons/icon-192x192.png?v=6cba562cbd10e31af925a976f3db73f7" alt="freeCodeCamp" class="friend-avatar">
      <h3 class="friend-name">freeCodeCamp</h3>
      <p class="friend-desc">免费编程学习平台，从零到全栈工程师</p>
      <div class="friend-tags">
        <span class="friend-tag">编程学习</span>
        <span class="friend-tag">免费</span>
        <span class="friend-tag">开源</span>
      </div>
    </a>

    <a href="https://developer.mozilla.org/" target="_blank" class="friend-card">
      <img src="https://developer.mozilla.org/favicon-48x48.cbbd161b.png" alt="MDN" class="friend-avatar">
      <h3 class="friend-name">MDN Web Docs</h3>
      <p class="friend-desc">Web 开发者的权威文档，前端开发的圣经</p>
      <div class="friend-tags">
        <span class="friend-tag">文档</span>
        <span class="friend-tag">Web</span>
        <span class="friend-tag">参考</span>
      </div>
    </a>
  </div>

  <!-- 添加友链 -->
  <div class="add-friend-section">
    <h3 class="add-friend-title">🤝 交换友链</h3>
    <p class="add-friend-desc">
      如果你也喜欢技术分享，热爱写作，欢迎与我交换友情链接。<br>
      请先添加本站，然后在评论区留言或发送邮件告知我你的站点信息。
    </p>
    <a href="mailto:alander@example.com" class="contact-btn">📮 联系我</a>
  </div>
</div>

<script>
// 卡片进入动画
document.addEventListener('DOMContentLoaded', function() {
  const cards = document.querySelectorAll('.friend-card');
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, index) => {
      if (entry.isIntersecting) {
        setTimeout(() => {
          entry.target.style.opacity = '1';
          entry.target.style.transform = 'translateY(0)';
        }, index * 100);
      }
    });
  }, { threshold: 0.1 });

  cards.forEach(card => {
    card.style.opacity = '0';
    card.style.transform = 'translateY(30px)';
    card.style.transition = 'all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275)';
    observer.observe(card);
  });
});
</script>
