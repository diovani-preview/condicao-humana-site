"use strict";

const state = {
  chapter: "todos",
  period: "todos",
  authorSearch: "",
  resourceCategory: "Todos",
  resourceSearch: "",
  questionIndex: 0,
  lastFocusedElement: null
};

const elements = {
  siteHeader: document.querySelector(".site-header"),
  menuButton: document.getElementById("menuButton"),
  mainNav: document.getElementById("mainNav"),
  progressBar: document.getElementById("readingProgressBar"),
  chapterGrid: document.getElementById("chapterGrid"),
  authorGrid: document.getElementById("authorGrid"),
  authorSearch: document.getElementById("authorSearch"),
  chapterFilter: document.getElementById("chapterFilter"),
  periodFilter: document.getElementById("periodFilter"),
  clearFilters: document.getElementById("clearFilters"),
  authorResultsSummary: document.getElementById("authorResultsSummary"),
  timeline: document.getElementById("timeline"),
  libraryTabs: document.getElementById("libraryTabs"),
  resourceSearch: document.getElementById("resourceSearch"),
  resourceGrid: document.getElementById("resourceGrid"),
  questionNumber: document.getElementById("questionNumber"),
  questionText: document.getElementById("questionText"),
  previousQuestion: document.getElementById("previousQuestion"),
  nextQuestion: document.getElementById("nextQuestion"),
  randomQuestion: document.getElementById("randomQuestion"),
  backToTop: document.getElementById("backToTop"),
  modal: document.getElementById("contentModal"),
  modalDialog: document.querySelector(".modal-dialog"),
  modalContent: document.getElementById("modalContent"),
  toast: document.getElementById("toast")
};

function escapeHTML(value) {
  return String(value)
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#039;");
}

function normalizeText(value) {
  return String(value)
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .toLowerCase()
    .trim();
}

function getInitials(name) {
  return name
    .split(" ")
    .filter((word) => word.length > 2)
    .slice(0, 2)
    .map((word) => word[0])
    .join("")
    .toUpperCase();
}

function chapterById(id) {
  return CAPITULOS.find((chapter) => chapter.id === id);
}

function renderChapters() {
  elements.chapterGrid.innerHTML = CAPITULOS.map((chapter) => {
    const relatedAuthors = AUTORES.filter((author) => author.capitulos.includes(chapter.id)).length;

    return `
      <article
        class="chapter-card reveal"
        tabindex="0"
        role="button"
        aria-label="Abrir capítulo ${escapeHTML(chapter.titulo)}"
        data-chapter-id="${escapeHTML(chapter.id)}"
        style="--accent: ${escapeHTML(chapter.cor)}"
      >
        <span class="chapter-index">Capítulo ${escapeHTML(chapter.numero)}</span>
        <div class="chapter-card-content">
          <h3>${escapeHTML(chapter.titulo)}</h3>
          <p class="chapter-question">${escapeHTML(chapter.questao)}</p>
          <div class="chapter-meta">
            <span>${relatedAuthors} autores relacionados</span>
            <span class="chapter-open" aria-hidden="true">↗</span>
          </div>
        </div>
      </article>
    `;
  }).join("");

  document.querySelectorAll("[data-chapter-id]").forEach((card) => {
    const open = () => openChapterModal(card.dataset.chapterId);
    card.addEventListener("click", open);
    card.addEventListener("keydown", (event) => {
      if (event.key === "Enter" || event.key === " ") {
        event.preventDefault();
        open();
      }
    });
  });
}

function populateAuthorFilters() {
  elements.chapterFilter.insertAdjacentHTML(
    "beforeend",
    CAPITULOS.map((chapter) => `<option value="${chapter.id}">${escapeHTML(chapter.titulo)}</option>`).join("")
  );

  const periods = [...new Set(AUTORES.map((author) => author.periodo))].sort((a, b) => a.localeCompare(b, "pt-BR"));
  elements.periodFilter.insertAdjacentHTML(
    "beforeend",
    periods.map((period) => `<option value="${escapeHTML(period)}">${escapeHTML(period)}</option>`).join("")
  );
}

function getFilteredAuthors() {
  const query = normalizeText(state.authorSearch);

  return AUTORES.filter((author) => {
    const chapterMatches = state.chapter === "todos" || author.capitulos.includes(state.chapter);
    const periodMatches = state.period === "todos" || author.periodo === state.period;
    const searchable = normalizeText([
      author.nome,
      author.pais,
      author.periodo,
      author.movimento,
      author.resumo,
      ...author.obras,
      ...author.temas
    ].join(" "));
    const searchMatches = !query || searchable.includes(query);

    return chapterMatches && periodMatches && searchMatches;
  });
}

function renderAuthors() {
  const authors = getFilteredAuthors();

  elements.authorResultsSummary.textContent = `${authors.length} autor${authors.length === 1 ? "" : "es"} encontrado${authors.length === 1 ? "" : "s"}.`;

  if (!authors.length) {
    elements.authorGrid.innerHTML = `
      <div class="empty-state">
        <h3>Nenhum autor encontrado</h3>
        <p>Experimente alterar os filtros ou pesquisar por outro termo.</p>
      </div>
    `;
    return;
  }

  elements.authorGrid.innerHTML = authors.map((author) => `
    <article
      class="author-card"
      tabindex="0"
      role="button"
      aria-label="Abrir informações sobre ${escapeHTML(author.nome)}"
      data-author-id="${escapeHTML(author.id)}"
      data-initials="${escapeHTML(getInitials(author.nome))}"
    >
      <span class="author-period">${escapeHTML(author.periodo)}</span>
      <h3>${escapeHTML(author.nome)}</h3>
      <p class="author-country">${escapeHTML(author.pais)} · ${escapeHTML(author.movimento)}</p>
      <p class="author-summary">${escapeHTML(author.resumo)}</p>
      <div class="author-tags">
        ${author.temas.slice(0, 4).map((theme) => `<span>${escapeHTML(theme)}</span>`).join("")}
      </div>
    </article>
  `).join("");

  document.querySelectorAll("[data-author-id]").forEach((card) => {
    const open = () => openAuthorModal(card.dataset.authorId);
    card.addEventListener("click", open);
    card.addEventListener("keydown", (event) => {
      if (event.key === "Enter" || event.key === " ") {
        event.preventDefault();
        open();
      }
    });
  });
}

function renderTimeline() {
  elements.timeline.innerHTML = LINHA_DO_TEMPO.map((item) => `
    <article class="timeline-item reveal">
      <span class="timeline-dot" aria-hidden="true"></span>
      <div class="timeline-date">${escapeHTML(item.periodo)}</div>
      <div class="timeline-content">
        <h3>${escapeHTML(item.titulo)}</h3>
        <p>${escapeHTML(item.descricao)}</p>
      </div>
    </article>
  `).join("");
}

function renderLibraryTabs() {
  const categories = ["Todos", ...new Set(RECURSOS.map((resource) => resource.categoria))];

  elements.libraryTabs.innerHTML = categories.map((category) => `
    <button
      class="library-tab ${category === state.resourceCategory ? "active" : ""}"
      type="button"
      role="tab"
      aria-selected="${category === state.resourceCategory}"
      data-resource-category="${escapeHTML(category)}"
    >
      ${escapeHTML(category)}
    </button>
  `).join("");

  elements.libraryTabs.querySelectorAll("[data-resource-category]").forEach((button) => {
    button.addEventListener("click", () => {
      state.resourceCategory = button.dataset.resourceCategory;
      renderLibraryTabs();
      renderResources();
    });
  });
}

function resourceIcon(type) {
  const normalizedType = normalizeText(type);
  if (normalizedType.includes("pdf")) return "▤";
  if (normalizedType.includes("google")) return "✎";
  if (normalizedType.includes("video")) return "▶";
  if (normalizedType.includes("podcast")) return "◉";
  if (normalizedType.includes("apresentacao")) return "▣";
  return "◇";
}

function getFilteredResources() {
  const query = normalizeText(state.resourceSearch);

  return RECURSOS.filter((resource) => {
    const categoryMatches = state.resourceCategory === "Todos" || resource.categoria === state.resourceCategory;
    const searchable = normalizeText([resource.titulo, resource.tipo, resource.categoria, resource.descricao].join(" "));
    return categoryMatches && (!query || searchable.includes(query));
  });
}

function renderResources() {
  const resources = getFilteredResources();

  if (!resources.length) {
    elements.resourceGrid.innerHTML = `
      <div class="empty-state">
        <h3>Nenhum material encontrado</h3>
        <p>Altere a categoria ou o termo pesquisado.</p>
      </div>
    `;
    return;
  }

  elements.resourceGrid.innerHTML = resources.map((resource) => {
    const chapter = resource.capitulo === "todos" ? "Todos os capítulos" : chapterById(resource.capitulo)?.titulo || "Geral";

    return `
      <article class="resource-card">
        <div class="resource-topline">
          <span class="resource-icon" aria-hidden="true">${resourceIcon(resource.tipo)}</span>
          <span class="resource-type">${escapeHTML(resource.tipo)}</span>
        </div>
        <h3>${escapeHTML(resource.titulo)}</h3>
        <p>${escapeHTML(resource.descricao)}</p>
        <div class="author-tags">
          <span>${escapeHTML(resource.categoria)}</span>
          <span>${escapeHTML(chapter)}</span>
        </div>
        <button class="button button-ghost" type="button" data-resource-id="${escapeHTML(resource.id)}">
          Acessar material ↗
        </button>
      </article>
    `;
  }).join("");

  elements.resourceGrid.querySelectorAll("[data-resource-id]").forEach((button) => {
    button.addEventListener("click", () => openResource(button.dataset.resourceId));
  });
}

function openResource(resourceId) {
  const resource = RECURSOS.find((item) => item.id === resourceId);
  if (!resource) return;

  if (!resource.url || resource.url === "#") {
    showToast("Este material está preparado para receber um link externo no arquivo dados.js.");
    return;
  }

  window.open(resource.url, "_blank", "noopener,noreferrer");
}

function renderQuestion() {
  const question = QUESTOES[state.questionIndex];
  elements.questionNumber.textContent = String(state.questionIndex + 1).padStart(2, "0");
  elements.questionText.textContent = question;
}

function changeQuestion(direction) {
  state.questionIndex = (state.questionIndex + direction + QUESTOES.length) % QUESTOES.length;
  renderQuestion();
}

function randomQuestion() {
  if (QUESTOES.length < 2) return;
  let nextIndex = state.questionIndex;
  while (nextIndex === state.questionIndex) {
    nextIndex = Math.floor(Math.random() * QUESTOES.length);
  }
  state.questionIndex = nextIndex;
  renderQuestion();
}

function openChapterModal(chapterId) {
  const chapter = chapterById(chapterId);
  if (!chapter) return;

  const authors = AUTORES.filter((author) => author.capitulos.includes(chapterId));

  elements.modalContent.style.setProperty("--modal-accent", chapter.cor);
  elements.modalContent.innerHTML = `
    <header class="modal-hero">
      <p class="section-kicker">CAPÍTULO ${escapeHTML(chapter.numero)}</p>
      <h2 id="modalTitle">${escapeHTML(chapter.titulo)}</h2>
      <p class="modal-subtitle">${escapeHTML(chapter.questao)}</p>
      <div class="modal-tags">
        ${chapter.temas.map((theme) => `<span>${escapeHTML(theme)}</span>`).join("")}
      </div>
    </header>

    <div class="modal-grid">
      <section class="modal-panel full">
        <h3>Apresentação</h3>
        <p>${escapeHTML(chapter.descricao)}</p>
      </section>

      <section class="modal-panel">
        <h3>Autores relacionados</h3>
        <ul class="modal-list-clean">
          ${authors.map((author) => `<li><strong>${escapeHTML(author.nome)}</strong><br />${escapeHTML(author.obras.slice(0, 2).join(" · "))}</li>`).join("")}
        </ul>
      </section>

      <section class="modal-panel">
        <h3>Diálogos filosóficos</h3>
        <ul>
          ${chapter.filosofos.map((philosopher) => `<li>${escapeHTML(philosopher)}</li>`).join("")}
        </ul>
      </section>

      <section class="modal-panel full">
        <h3>Possibilidades de atividade</h3>
        <ul>
          ${chapter.atividades.map((activity) => `<li>${escapeHTML(activity)}</li>`).join("")}
        </ul>
      </section>
    </div>
  `;

  openModal();
}

function openAuthorModal(authorId) {
  const author = AUTORES.find((item) => item.id === authorId);
  if (!author) return;

  const relatedChapters = author.capitulos.map(chapterById).filter(Boolean);
  const accent = relatedChapters[0]?.cor || "#7d95d9";

  elements.modalContent.style.setProperty("--modal-accent", accent);
  elements.modalContent.innerHTML = `
    <header class="modal-hero">
      <p class="section-kicker">${escapeHTML(author.periodo)} · ${escapeHTML(author.movimento)}</p>
      <h2 id="modalTitle">${escapeHTML(author.nome)}</h2>
      <p class="modal-subtitle">${escapeHTML(author.pais)}</p>
      <div class="modal-tags">
        ${author.temas.map((theme) => `<span>${escapeHTML(theme)}</span>`).join("")}
      </div>
    </header>

    <div class="modal-grid">
      <section class="modal-panel full">
        <h3>Contribuição ao painel</h3>
        <p>${escapeHTML(author.resumo)}</p>
      </section>

      <section class="modal-panel">
        <h3>Obras selecionadas</h3>
        <ul class="modal-list-clean">
          ${author.obras.map((work) => `<li>${escapeHTML(work)}</li>`).join("")}
        </ul>
      </section>

      <section class="modal-panel">
        <h3>Capítulos relacionados</h3>
        <ul class="modal-list-clean">
          ${relatedChapters.map((chapter) => `<li><strong>${escapeHTML(chapter.titulo)}</strong><br />${escapeHTML(chapter.questao)}</li>`).join("")}
        </ul>
      </section>
    </div>
  `;

  openModal();
}

function openModal() {
  state.lastFocusedElement = document.activeElement;
  elements.modal.classList.add("open");
  elements.modal.setAttribute("aria-hidden", "false");
  document.body.classList.add("modal-open");
  elements.modal.querySelector(".modal-close").focus();
}

function closeModal() {
  elements.modal.classList.remove("open");
  elements.modal.setAttribute("aria-hidden", "true");
  document.body.classList.remove("modal-open");
  if (state.lastFocusedElement) state.lastFocusedElement.focus();
}

function trapFocus(event) {
  if (!elements.modal.classList.contains("open") || event.key !== "Tab") return;

  const focusable = elements.modalDialog.querySelectorAll(
    'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
  );

  if (!focusable.length) return;

  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault();
    last.focus();
  } else if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault();
    first.focus();
  }
}

let toastTimer;
function showToast(message) {
  clearTimeout(toastTimer);
  elements.toast.textContent = message;
  elements.toast.classList.add("show");
  toastTimer = setTimeout(() => elements.toast.classList.remove("show"), 3200);
}

function initRevealObserver() {
  const revealElements = document.querySelectorAll(".reveal");

  if (!("IntersectionObserver" in window)) {
    revealElements.forEach((element) => element.classList.add("visible"));
    return;
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  revealElements.forEach((element) => observer.observe(element));
}

function updateScrollUI() {
  const scrollTop = window.scrollY;
  const maxScroll = document.documentElement.scrollHeight - window.innerHeight;
  const progress = maxScroll > 0 ? (scrollTop / maxScroll) * 100 : 0;

  elements.progressBar.style.width = `${progress}%`;
  elements.siteHeader.classList.toggle("scrolled", scrollTop > 30);
  elements.backToTop.classList.toggle("visible", scrollTop > 700);
}

function updateActiveNavigation() {
  const sections = document.querySelectorAll("main section[id]");
  const links = document.querySelectorAll(".main-nav a");
  let current = "inicio";

  sections.forEach((section) => {
    const top = section.offsetTop - 140;
    if (window.scrollY >= top) current = section.id;
  });

  links.forEach((link) => {
    link.classList.toggle("active", link.getAttribute("href") === `#${current}`);
  });
}

function closeMobileMenu() {
  elements.mainNav.classList.remove("open");
  elements.menuButton.classList.remove("is-open");
  elements.menuButton.setAttribute("aria-expanded", "false");
}

function bindEvents() {
  elements.menuButton.addEventListener("click", () => {
    const open = elements.mainNav.classList.toggle("open");
    elements.menuButton.classList.toggle("is-open", open);
    elements.menuButton.setAttribute("aria-expanded", String(open));
  });

  elements.mainNav.querySelectorAll("a").forEach((link) => {
    link.addEventListener("click", closeMobileMenu);
  });

  elements.authorSearch.addEventListener("input", (event) => {
    state.authorSearch = event.target.value;
    renderAuthors();
  });

  elements.chapterFilter.addEventListener("change", (event) => {
    state.chapter = event.target.value;
    renderAuthors();
  });

  elements.periodFilter.addEventListener("change", (event) => {
    state.period = event.target.value;
    renderAuthors();
  });

  elements.clearFilters.addEventListener("click", () => {
    state.chapter = "todos";
    state.period = "todos";
    state.authorSearch = "";
    elements.authorSearch.value = "";
    elements.chapterFilter.value = "todos";
    elements.periodFilter.value = "todos";
    renderAuthors();
  });

  elements.resourceSearch.addEventListener("input", (event) => {
    state.resourceSearch = event.target.value;
    renderResources();
  });

  elements.previousQuestion.addEventListener("click", () => changeQuestion(-1));
  elements.nextQuestion.addEventListener("click", () => changeQuestion(1));
  elements.randomQuestion.addEventListener("click", randomQuestion);

  elements.backToTop.addEventListener("click", () => window.scrollTo({ top: 0, behavior: "smooth" }));

  document.querySelectorAll("[data-close-modal]").forEach((element) => {
    element.addEventListener("click", closeModal);
  });

  document.addEventListener("keydown", (event) => {
    if (event.key === "Escape" && elements.modal.classList.contains("open")) closeModal();
    trapFocus(event);
  });

  window.addEventListener("scroll", () => {
    updateScrollUI();
    updateActiveNavigation();
  }, { passive: true });

  window.addEventListener("resize", () => {
    if (window.innerWidth > 1040) closeMobileMenu();
  });
}

function init() {
  renderChapters();
  populateAuthorFilters();
  renderAuthors();
  renderTimeline();
  renderLibraryTabs();
  renderResources();
  renderQuestion();
  bindEvents();
  updateScrollUI();
  updateActiveNavigation();
  initRevealObserver();
}

if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", init, { once: true });
} else {
  init();
}
