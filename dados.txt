/*
  CONDIÇÃO HUMANA — ARQUIVO DE DADOS
  -----------------------------------
  Edite este arquivo para incluir novos autores, obras e materiais externos.
  Para links ainda não definidos, mantenha url: "#".
*/

const CAPITULOS = [
  {
    id: "identidade",
    numero: "01",
    titulo: "Identidade",
    cor: "#738bd0",
    questao: "Quem somos e até que ponto conhecemos a nós mesmos?",
    descricao: "Investiga identidade, consciência, memória, aparência, realidade e construção do eu.",
    temas: ["identidade", "consciência", "memória", "autoconhecimento", "subjetividade", "alienação"],
    filosofos: ["Sócrates", "Platão", "Descartes", "David Hume", "Nietzsche", "Paul Ricoeur"],
    atividades: [
      "Produzir um autorretrato filosófico.",
      "Comparar memória, identidade e ponto de vista em diferentes narradores.",
      "Analisar a transformação de Gregor Samsa em A Metamorfose.",
      "Criar um mapa da identidade de uma personagem literária."
    ]
  },
  {
    id: "existencia",
    numero: "02",
    titulo: "Existência",
    cor: "#876cac",
    questao: "A vida possui sentido diante do sofrimento, da morte e da solidão?",
    descricao: "Reúne reflexões sobre absurdo, angústia, finitude, esperança, fé e busca de sentido.",
    temas: ["sentido da vida", "absurdo", "angústia", "solidão", "morte", "esperança"],
    filosofos: ["Epicuro", "Kierkegaard", "Nietzsche", "Heidegger", "Camus", "Sartre"],
    atividades: [
      "Comparar o absurdo em Camus e Kafka.",
      "Escrever sobre aquilo que torna uma vida significativa.",
      "Analisar a consciência da morte em A Morte de Ivan Ilitch.",
      "Construir uma linha do tempo das crises de uma personagem."
    ]
  },
  {
    id: "liberdade",
    numero: "03",
    titulo: "Liberdade",
    cor: "#c59b58",
    questao: "Somos verdadeiramente livres e responsáveis por nossas escolhas?",
    descricao: "Explora liberdade, culpa, dever, responsabilidade, intenção, consequência, bem e mal.",
    temas: ["liberdade", "responsabilidade", "culpa", "dever", "escolha", "bem e mal"],
    filosofos: ["Aristóteles", "Santo Agostinho", "Kant", "Nietzsche", "Sartre", "Simone de Beauvoir"],
    atividades: [
      "Realizar um tribunal filosófico de uma personagem.",
      "Comparar intenção e consequência em um dilema moral.",
      "Elaborar uma árvore de decisões.",
      "Produzir uma carta de defesa ou acusação de uma personagem."
    ]
  },
  {
    id: "poder",
    numero: "04",
    titulo: "Poder",
    cor: "#9f5f58",
    questao: "Como o poder, a desigualdade e a violência podem desumanizar as pessoas?",
    descricao: "Aborda autoritarismo, vigilância, pobreza, racismo, exploração, tecnologia e resistência.",
    temas: ["poder", "desigualdade", "violência", "vigilância", "racismo", "resistência"],
    filosofos: ["Hobbes", "Rousseau", "Marx", "Hannah Arendt", "Foucault", "Achille Mbembe"],
    atividades: [
      "Mapear as formas de poder presentes em uma obra.",
      "Comparar 1984 com formas contemporâneas de vigilância.",
      "Analisar a linguagem como instrumento de controle.",
      "Elaborar uma carta de direitos para uma sociedade fictícia."
    ]
  },
  {
    id: "memoria",
    numero: "05",
    titulo: "Memória",
    cor: "#708d7f",
    questao: "Como a memória, a história e as narrativas constroem nossa identidade?",
    descricao: "Relaciona memória individual e coletiva, história, ancestralidade, testemunho e pertencimento.",
    temas: ["memória", "história", "identidade cultural", "ancestralidade", "testemunho", "esquecimento"],
    filosofos: ["Santo Agostinho", "Walter Benjamin", "Maurice Halbwachs", "Paul Ricoeur", "Foucault", "Ailton Krenak"],
    atividades: [
      "Construir uma árvore de memórias familiares ou comunitárias.",
      "Comparar memória individual e memória coletiva.",
      "Analisar a repetição histórica em Cem Anos de Solidão.",
      "Criar um arquivo digital de narrativas da comunidade."
    ]
  }
];

const AUTORES = [
  {
    id: "machado-assis",
    nome: "Machado de Assis",
    pais: "Brasil",
    periodo: "Século XIX",
    movimento: "Realismo brasileiro",
    capitulos: ["identidade", "liberdade", "memoria"],
    resumo: "Investiga autoengano, memória, interesses pessoais, ciúme, hipocrisia e limites do narrador.",
    obras: ["Dom Casmurro", "Memórias Póstumas de Brás Cubas", "Quincas Borba"],
    temas: ["identidade", "memória", "autoengano", "moralidade"]
  },
  {
    id: "clarice-lispector",
    nome: "Clarice Lispector",
    pais: "Brasil",
    periodo: "Século XX",
    movimento: "Modernismo brasileiro",
    capitulos: ["identidade", "existencia"],
    resumo: "Explora consciência, linguagem, estranhamento, existência, identidade e incomunicabilidade.",
    obras: ["A Hora da Estrela", "A Paixão Segundo G.H.", "Perto do Coração Selvagem"],
    temas: ["consciência", "existência", "identidade", "linguagem"]
  },
  {
    id: "franz-kafka",
    nome: "Franz Kafka",
    pais: "Império Austro-Húngaro / Tchéquia",
    periodo: "Século XX",
    movimento: "Modernismo europeu",
    capitulos: ["identidade", "existencia", "poder"],
    resumo: "Representa alienação, absurdo, burocracia, impotência e perda da identidade.",
    obras: ["A Metamorfose", "O Processo", "O Castelo"],
    temas: ["alienação", "absurdo", "burocracia", "identidade"]
  },
  {
    id: "fernando-pessoa",
    nome: "Fernando Pessoa",
    pais: "Portugal",
    periodo: "Século XX",
    movimento: "Modernismo português",
    capitulos: ["identidade", "existencia"],
    resumo: "Examina a multiplicidade do eu, a fragmentação da identidade e a inquietação existencial.",
    obras: ["Livro do Desassossego", "Mensagem", "Poemas dos heterônimos"],
    temas: ["multiplicidade do eu", "identidade", "angústia", "linguagem"]
  },
  {
    id: "jorge-luis-borges",
    nome: "Jorge Luis Borges",
    pais: "Argentina",
    periodo: "Século XX",
    movimento: "Literatura fantástica",
    capitulos: ["identidade", "memoria"],
    resumo: "Relaciona tempo, memória, infinito, labirinto, realidade e conhecimento.",
    obras: ["Ficções", "O Aleph", "O Livro de Areia"],
    temas: ["tempo", "memória", "realidade", "conhecimento"]
  },
  {
    id: "virginia-woolf",
    nome: "Virginia Woolf",
    pais: "Reino Unido",
    periodo: "Século XX",
    movimento: "Modernismo inglês",
    capitulos: ["identidade", "memoria"],
    resumo: "Investiga vida interior, memória, tempo, identidade e experiência feminina.",
    obras: ["Mrs. Dalloway", "Ao Farol", "Orlando"],
    temas: ["consciência", "memória", "tempo", "identidade"]
  },
  {
    id: "fiodor-dostoievski",
    nome: "Fiódor Dostoiévski",
    pais: "Rússia",
    periodo: "Século XIX",
    movimento: "Realismo russo",
    capitulos: ["existencia", "liberdade"],
    resumo: "Aprofunda culpa, sofrimento, fé, liberdade, responsabilidade e conflito interior.",
    obras: ["Crime e Castigo", "Os Irmãos Karamázov", "Memórias do Subsolo"],
    temas: ["culpa", "liberdade", "sofrimento", "responsabilidade"]
  },
  {
    id: "albert-camus",
    nome: "Albert Camus",
    pais: "França / Argélia",
    periodo: "Século XX",
    movimento: "Literatura do absurdo",
    capitulos: ["existencia", "liberdade"],
    resumo: "Discute absurdo, morte, revolta, solidariedade e busca de sentido.",
    obras: ["O Estrangeiro", "A Peste", "O Mito de Sísifo"],
    temas: ["absurdo", "revolta", "morte", "solidariedade"]
  },
  {
    id: "jean-paul-sartre",
    nome: "Jean-Paul Sartre",
    pais: "França",
    periodo: "Século XX",
    movimento: "Existencialismo",
    capitulos: ["existencia", "liberdade"],
    resumo: "Relaciona existência, angústia, escolha, responsabilidade e relação com o outro.",
    obras: ["A Náusea", "Entre Quatro Paredes", "As Moscas"],
    temas: ["existência", "liberdade", "angústia", "responsabilidade"]
  },
  {
    id: "liev-tolstoi",
    nome: "Liev Tolstói",
    pais: "Rússia",
    periodo: "Século XIX",
    movimento: "Realismo russo",
    capitulos: ["existencia", "liberdade"],
    resumo: "Reflete sobre finitude, autenticidade, culpa, espiritualidade e revisão da própria vida.",
    obras: ["A Morte de Ivan Ilitch", "Guerra e Paz", "Anna Kariênina"],
    temas: ["morte", "autenticidade", "culpa", "sentido da vida"]
  },
  {
    id: "jose-saramago",
    nome: "José Saramago",
    pais: "Portugal",
    periodo: "Século XX e XXI",
    movimento: "Literatura contemporânea",
    capitulos: ["existencia", "liberdade", "poder"],
    resumo: "Investiga fragilidade social, poder, morte, responsabilidade coletiva e solidariedade.",
    obras: ["Ensaio sobre a Cegueira", "A Caverna", "As Intermitências da Morte"],
    temas: ["poder", "morte", "solidariedade", "responsabilidade coletiva"]
  },
  {
    id: "guimaraes-rosa",
    nome: "João Guimarães Rosa",
    pais: "Brasil",
    periodo: "Século XX",
    movimento: "Modernismo brasileiro",
    capitulos: ["existencia", "liberdade"],
    resumo: "Reflete sobre medo, destino, bem, mal, linguagem e travessia existencial.",
    obras: ["Grande Sertão: Veredas", "Sagarana", "Primeiras Estórias"],
    temas: ["bem e mal", "destino", "linguagem", "existência"]
  },
  {
    id: "william-shakespeare",
    nome: "William Shakespeare",
    pais: "Inglaterra",
    periodo: "Séculos XVI e XVII",
    movimento: "Renascimento inglês",
    capitulos: ["liberdade", "poder"],
    resumo: "Apresenta ambição, poder, culpa, vingança, dúvida e consequências das escolhas.",
    obras: ["Hamlet", "Macbeth", "Rei Lear"],
    temas: ["ambição", "culpa", "poder", "escolha"]
  },
  {
    id: "simone-de-beauvoir",
    nome: "Simone de Beauvoir",
    pais: "França",
    periodo: "Século XX",
    movimento: "Existencialismo",
    capitulos: ["liberdade", "identidade"],
    resumo: "Relaciona liberdade, responsabilidade, opressão e construção da identidade.",
    obras: ["Todos os Homens São Mortais", "A Convidada", "Os Mandarins"],
    temas: ["liberdade", "responsabilidade", "opressão", "identidade"]
  },
  {
    id: "george-orwell",
    nome: "George Orwell",
    pais: "Reino Unido",
    periodo: "Século XX",
    movimento: "Literatura política e distópica",
    capitulos: ["poder"],
    resumo: "Critica autoritarismo, vigilância, propaganda, censura e manipulação da verdade.",
    obras: ["1984", "A Revolução dos Bichos", "Na Pior em Paris e Londres"],
    temas: ["autoritarismo", "vigilância", "linguagem", "propaganda"]
  },
  {
    id: "aldous-huxley",
    nome: "Aldous Huxley",
    pais: "Reino Unido",
    periodo: "Século XX",
    movimento: "Literatura distópica",
    capitulos: ["poder"],
    resumo: "Problematiza condicionamento, consumo, tecnologia, prazer e controle social.",
    obras: ["Admirável Mundo Novo", "A Ilha", "Contraponto"],
    temas: ["tecnologia", "controle social", "consumo", "condicionamento"]
  },
  {
    id: "graciliano-ramos",
    nome: "Graciliano Ramos",
    pais: "Brasil",
    periodo: "Século XX",
    movimento: "Modernismo brasileiro",
    capitulos: ["poder", "existencia"],
    resumo: "Denuncia miséria, autoritarismo, exploração, seca e desumanização.",
    obras: ["Vidas Secas", "Memórias do Cárcere", "São Bernardo"],
    temas: ["pobreza", "autoritarismo", "desumanização", "violência"]
  },
  {
    id: "lima-barreto",
    nome: "Lima Barreto",
    pais: "Brasil",
    periodo: "Século XX",
    movimento: "Pré-modernismo brasileiro",
    capitulos: ["poder", "identidade"],
    resumo: "Critica burocracia, racismo, nacionalismo e exclusão social.",
    obras: ["Triste Fim de Policarpo Quaresma", "Clara dos Anjos", "Recordações do Escrivão Isaías Caminha"],
    temas: ["racismo", "burocracia", "nacionalismo", "exclusão"]
  },
  {
    id: "carolina-maria",
    nome: "Carolina Maria de Jesus",
    pais: "Brasil",
    periodo: "Século XX",
    movimento: "Literatura de testemunho",
    capitulos: ["poder", "memoria"],
    resumo: "Registra fome, pobreza urbana, racismo, maternidade e exclusão social.",
    obras: ["Quarto de Despejo", "Casa de Alvenaria", "Diário de Bitita"],
    temas: ["fome", "racismo", "memória social", "exclusão"]
  },
  {
    id: "conceicao-evaristo",
    nome: "Conceição Evaristo",
    pais: "Brasil",
    periodo: "Contemporâneo",
    movimento: "Literatura brasileira contemporânea",
    capitulos: ["poder", "memoria", "identidade"],
    resumo: "Relaciona escrevivência, ancestralidade, racismo, memória, violência e resistência.",
    obras: ["Olhos d’Água", "Becos da Memória", "Ponciá Vicêncio"],
    temas: ["ancestralidade", "racismo", "memória", "resistência"]
  },
  {
    id: "toni-morrison",
    nome: "Toni Morrison",
    pais: "Estados Unidos",
    periodo: "Século XX e XXI",
    movimento: "Literatura contemporânea",
    capitulos: ["poder", "memoria", "identidade"],
    resumo: "Investiga escravidão, trauma, racismo, memória, identidade e pertencimento.",
    obras: ["Amada", "O Olho Mais Azul", "Canção de Salomão"],
    temas: ["trauma", "racismo", "memória", "identidade"]
  },
  {
    id: "primo-levi",
    nome: "Primo Levi",
    pais: "Itália",
    periodo: "Século XX",
    movimento: "Literatura de testemunho",
    capitulos: ["poder", "memoria"],
    resumo: "Reflete sobre violência extrema, dignidade, desumanização, testemunho e memória histórica.",
    obras: ["É Isto um Homem?", "A Trégua", "Os Afogados e os Sobreviventes"],
    temas: ["desumanização", "testemunho", "memória", "dignidade"]
  },
  {
    id: "gabriel-garcia-marquez",
    nome: "Gabriel García Márquez",
    pais: "Colômbia",
    periodo: "Século XX",
    movimento: "Realismo mágico e boom latino-americano",
    capitulos: ["memoria", "poder", "existencia"],
    resumo: "Relaciona solidão, memória, violência, destino, amor e repetição histórica.",
    obras: ["Cem Anos de Solidão", "Crônica de uma Morte Anunciada", "O Coronel Não Tem Quem lhe Escreva"],
    temas: ["solidão", "memória", "violência", "história"]
  },
  {
    id: "juan-rulfo",
    nome: "Juan Rulfo",
    pais: "México",
    periodo: "Século XX",
    movimento: "Literatura latino-americana",
    capitulos: ["memoria", "existencia"],
    resumo: "Explora morte, ancestralidade, culpa, silêncio, violência e memória coletiva.",
    obras: ["Pedro Páramo", "Chão em Chamas"],
    temas: ["morte", "ancestralidade", "culpa", "memória"]
  },
  {
    id: "ailton-krenak",
    nome: "Ailton Krenak",
    pais: "Brasil",
    periodo: "Contemporâneo",
    movimento: "Pensamento indígena contemporâneo",
    capitulos: ["memoria", "poder"],
    resumo: "Relaciona ancestralidade, natureza, identidade, território e crítica ao modelo civilizatório.",
    obras: ["Ideias para Adiar o Fim do Mundo", "A Vida Não É Útil", "Futuro Ancestral"],
    temas: ["ancestralidade", "natureza", "território", "identidade"]
  }
];

const LINHA_DO_TEMPO = [
  {
    periodo: "Séculos XVI–XVII",
    titulo: "Renascimento e tragédia humana",
    descricao: "Shakespeare investiga ambição, poder, consciência, culpa e instabilidade das escolhas humanas."
  },
  {
    periodo: "Século XIX",
    titulo: "Realismo e conflitos morais",
    descricao: "Tolstói, Dostoiévski e Machado de Assis aprofundam culpa, sociedade, memória, liberdade e autoengano."
  },
  {
    periodo: "Início do século XX",
    titulo: "Modernismo e crise do sujeito",
    descricao: "Kafka, Pessoa, Woolf e Lima Barreto representam fragmentação, alienação, identidade e transformação social."
  },
  {
    periodo: "Meados do século XX",
    titulo: "Existencialismo, distopia e testemunho",
    descricao: "Camus, Sartre, Orwell, Huxley, Graciliano Ramos e Primo Levi discutem absurdo, liberdade, poder e desumanização."
  },
  {
    periodo: "Boom latino-americano",
    titulo: "Memória, mito e história",
    descricao: "García Márquez, Borges e Juan Rulfo reinventam o tempo, a memória e a experiência histórica da América Latina."
  },
  {
    periodo: "Contemporaneidade",
    titulo: "Vozes, ancestralidades e novas narrativas",
    descricao: "Conceição Evaristo, Toni Morrison e Ailton Krenak ampliam o debate sobre identidade, memória, racismo, território e resistência."
  }
];

const RECURSOS = [
  {
    id: "recurso-01",
    titulo: "Introdução: literatura e condição humana",
    tipo: "PDF",
    categoria: "Textos",
    capitulo: "todos",
    descricao: "Material introdutório para apresentar o diálogo entre literatura e filosofia.",
    url: "#"
  },
  {
    id: "recurso-02",
    titulo: "Roteiro de leitura — Identidade",
    tipo: "Google Docs",
    categoria: "Roteiros",
    capitulo: "identidade",
    descricao: "Documento com questões orientadoras para leitura, análise e debate.",
    url: "#"
  },
  {
    id: "recurso-03",
    titulo: "Linha do tempo dos autores",
    tipo: "Apresentação",
    categoria: "Apresentações",
    capitulo: "todos",
    descricao: "Apresentação com autores, movimentos literários e principais obras.",
    url: "#"
  },
  {
    id: "recurso-04",
    titulo: "Camus, Kafka e o absurdo",
    tipo: "Artigo",
    categoria: "Artigos",
    capitulo: "existencia",
    descricao: "Texto comparativo sobre absurdo, angústia e incomunicabilidade.",
    url: "#"
  },
  {
    id: "recurso-05",
    titulo: "Liberdade e responsabilidade moral",
    tipo: "PDF",
    categoria: "Textos",
    capitulo: "liberdade",
    descricao: "Material para relacionar dilemas literários a conceitos éticos.",
    url: "#"
  },
  {
    id: "recurso-06",
    titulo: "Distopia, vigilância e poder",
    tipo: "Vídeo",
    categoria: "Audiovisual",
    capitulo: "poder",
    descricao: "Espaço reservado para videoaula, documentário ou análise cinematográfica.",
    url: "#"
  },
  {
    id: "recurso-07",
    titulo: "Memória individual e memória coletiva",
    tipo: "Google Docs",
    categoria: "Roteiros",
    capitulo: "memoria",
    descricao: "Atividade comparativa sobre lembrança, testemunho e identidade.",
    url: "#"
  },
  {
    id: "recurso-08",
    titulo: "Podcast — Vozes da condição humana",
    tipo: "Podcast",
    categoria: "Audiovisual",
    capitulo: "todos",
    descricao: "Espaço para episódios sobre autores, obras e problemas filosóficos.",
    url: "#"
  },
  {
    id: "recurso-09",
    titulo: "Atividade integradora",
    tipo: "Google Docs",
    categoria: "Atividades",
    capitulo: "todos",
    descricao: "Modelo para mostra literária, júri simulado, podcast ou vídeo-ensaio.",
    url: "#"
  }
];

const QUESTOES = [
  "Somos aquilo que lembramos?",
  "Uma pessoa pode fugir de sua própria identidade?",
  "A liberdade existe quando não escolhemos nossas condições de vida?",
  "O sofrimento torna a vida sem sentido?",
  "Quem controla a linguagem controla a realidade?",
  "O esquecimento pode ser uma forma de violência?",
  "Uma ação injusta pode ter uma finalidade justa?",
  "Até onde a tecnologia deve interferir na vida humana?",
  "Uma sociedade pode ser livre e desigual ao mesmo tempo?",
  "A literatura revela verdades que a história não consegue registrar?",
  "É possível conhecer plenamente a si mesmo?",
  "A responsabilidade moral diminui quando agimos sob pressão?",
  "A memória nos liberta do passado ou nos mantém presos a ele?",
  "O poder transforma as pessoas ou apenas revela o que já existia nelas?",
  "A vida precisa ter um sentido universal para ser significativa?"
];
