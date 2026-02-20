# 📚 DOCUMENTAÇÃO COMPLETA DO CÓDIGO - MDK BARBER

## 📁 ESTRUTURA DE ARQUIVOS

```
├── index.html          # Estrutura HTML do site
├── style.css           # Estilos e design visual
├── scripty.js          # Lógica e funcionalidades JavaScript
├── imagen.jpeg         # Logo da barbearia
├── ADMIN-INFO.txt      # Informações de acesso admin
└── DOCUMENTACAO-CODIGO.md  # Este arquivo
```

---

## 🎯 INDEX.HTML - ESTRUTURA DO SITE

### 📌 SEÇÕES PRINCIPAIS (em ordem)

#### 1. **HEADER** (Cabeçalho Fixo)
- **Localização:** Linhas 16-50
- **Componentes:**
  - Logo da barbearia com imagem e texto
  - Menu de navegação (Sobre, Galeria, Serviços, Localização, Agendar)
  - Botão menu mobile (hambúrguer)
  - Banner de promoção (aparece quando há promoção ativa)

#### 2. **HERO SECTION** (Seção Principal)
- **Localização:** Linhas 52-90
- **Componentes:**
  - Título principal com animação
  - Subtítulo descritivo
  - Botões de ação (Agendar Agora, Ver Serviços)
  - Estatísticas (5000+ clientes, 4.9 avaliação, 8 anos)
  - Indicador de scroll animado

#### 3. **SOBRE SECTION** (Sobre a Barbearia)
- **Localização:** Linhas 92-130
- **Componentes:**
  - Texto sobre a história da barbearia
  - Lista de features (Profissionais Certificados, Produtos Premium, etc)
  - Imagem do interior da barbearia
  - Badge flutuante "Melhor Barbearia 2024"

#### 4. **GALERIA SECTION** (Fotos dos Cortes)
- **Localização:** Linhas 132-200
- **Componentes:**
  - Grid de fotos (6 itens padrão, dinâmico via admin)
  - Overlay com informações ao passar o mouse
  - Tags de categoria (Popular, Premium, Executivo, etc)
  - **Gerenciável pelo Admin**

#### 5. **SERVIÇOS SECTION** (Cards de Serviços)
- **Localização:** Linhas 202-280
- **Componentes:**
  - Cards de serviços com ícones
  - Preços e duração
  - Lista de itens inclusos
  - Badge "Mais Popular" no serviço destacado
  - Botão "Selecionar" que leva ao agendamento
  - **Gerenciável pelo Admin**

#### 6. **AGENDAMENTO SECTION** (Formulário de Agendamento)
- **Localização:** Linhas 282-360
- **Componentes:**
  - Campos: Nome, Telefone, Serviço, Data
  - Grade de horários disponíveis (atualiza conforme a data)
  - Horários ocupados (bloqueados e marcados)
  - Resumo do agendamento
  - Opções de pagamento (PIX, Cartão, Dinheiro)
  - Modal de confirmação com detalhes do pagamento

#### 7. **LOCALIZAÇÃO SECTION** (Mapa e Contato)
- **Localização:** Linhas 362-450
- **Componentes:**
  - Cards informativos (Endereço, Horário, Contato, Estacionamento)
  - Mapa do Google Maps incorporado
  - Botão para abrir no app do Google Maps
  - Links de contato (WhatsApp, Email, Instagram)
  - **Gerenciável pelo Admin**

#### 8. **CTA SECTION** (Call-to-Action)
- **Localização:** Linhas 452-470
- **Componentes:**
  - Título motivacional
  - Botões de ação (Agendar, WhatsApp)
  - Fundo dourado destacado

#### 9. **PAINEL ADMIN** (Modal Administrativo)
- **Localização:** Linhas 472-650
- **Componentes:**
  - Tela de login (usuário e senha)
  - 5 Abas de gerenciamento:
    1. **Galeria:** Upload de fotos, adicionar/remover
    2. **Serviços:** Criar/editar/remover serviços e preços
    3. **Promoções:** Criar promoções com desconto e período
    4. **Localização:** Configurar endereço e mapa
    5. **Agendamentos:** Ver e liberar horários ocupados

#### 10. **FOOTER** (Rodapé)
- **Localização:** Linhas 652-700
- **Componentes:**
  - Logo e descrição
  - Redes sociais
  - Horário de funcionamento
  - Informações de contato
  - Copyright

#### 11. **BOTÕES FLUTUANTES**
- **WhatsApp:** Botão verde fixo no canto inferior direito
- **Admin:** Botão dourado com ícone de cadeado (acima do WhatsApp)

---

## 🎨 STYLE.CSS - ESTILOS E DESIGN

### 📌 ORGANIZAÇÃO DO CSS (em ordem)

#### 1. **VARIÁVEIS CSS** (Linhas 1-15)
```css
--primary-gold: #c9a227    /* Dourado principal */
--gold-light: #e6c55c      /* Dourado claro */
--gold-dark: #a88820       /* Dourado escuro */
--bg-dark: #0d0d0d         /* Fundo escuro */
--bg-medium: #1a1a1a       /* Fundo médio */
--text-light: #f5f5f5      /* Texto claro */
```

#### 2. **RESET E BASE** (Linhas 16-40)
- Reset de margens e paddings
- Scroll suave
- Fonte padrão Montserrat

#### 3. **HEADER** (Linhas 41-120)
- Header fixo com backdrop blur
- Logo com imagem circular
- Menu de navegação
- Botão mobile hambúrguer
- Efeito de scroll (muda padding)

#### 4. **HERO SECTION** (Linhas 121-250)
- Background com imagem e overlay
- Animações de entrada (fadeInUp)
- Estatísticas com ícones
- Indicador de scroll animado (bounce)

#### 5. **SEÇÕES GERAIS** (Linhas 251-300)
- Badges de seção
- Títulos e subtítulos
- Espaçamentos padrão

#### 6. **SOBRE** (Linhas 301-380)
- Grid de 2 colunas
- Features com ícones
- Imagem com badge flutuante

#### 7. **GALERIA** (Linhas 381-480)
- Grid responsivo de 3 colunas
- Overlay com efeito hover
- Tags coloridas
- Zoom na imagem ao hover

#### 8. **SERVIÇOS** (Linhas 481-650)
- Cards com borda animada
- Ícones rotativos ao hover
- Badge "Mais Popular"
- Lista de itens inclusos
- Preços com desconto riscado

#### 9. **AGENDAMENTO** (Linhas 651-850)
- Formulário estilizado
- Grade de horários clicáveis
- Horários ocupados (desabilitados)
- Resumo do agendamento
- Botões de pagamento
- Modal de confirmação

#### 10. **LOCALIZAÇÃO** (Linhas 851-1000)
- Cards informativos com ícones
- Mapa incorporado
- Botão flutuante no mapa
- Lista de horários
- Links de contato

#### 11. **CTA SECTION** (Linhas 1001-1050)
- Fundo gradiente dourado
- Botões invertidos (preto no dourado)

#### 12. **PAINEL ADMIN** (Linhas 1051-1400)
- Modal fullscreen
- Tabs de navegação
- Formulários estilizados
- Upload de imagens
- Listas de gerenciamento
- Botões de ação (editar, remover, destacar)

#### 13. **FOOTER** (Linhas 1401-1500)
- Grid de 3 colunas
- Redes sociais circulares
- Listas de informações

#### 14. **BOTÕES FLUTUANTES** (Linhas 1501-1550)
- WhatsApp com animação pulse
- Admin com efeito hover

#### 15. **RESPONSIVO** (Linhas 1551-1700)
- Breakpoints: 1024px, 768px, 480px
- Menu mobile
- Grids adaptáveis
- Tamanhos de fonte reduzidos

---

## ⚙️ SCRIPTY.JS - FUNCIONALIDADES

### 📌 VARIÁVEIS GLOBAIS

```javascript
// Credenciais Admin
ADMIN_CREDENTIALS = { user: 'admin', pass: 'mdk2024' }

// Estado do Admin
adminLogado = boolean (localStorage)

// Dados Armazenados (localStorage)
servicosDisponiveis = array de objetos
promocoesAtivas = array de objetos
galeriaFotos = array de objetos
dadosLocalizacao = objeto
horariosOcupados = objeto { 'data': ['horarios'] }

// Agendamento Atual
agendamentoAtual = { servico, preco, data, horario, pagamento }

// Horários Disponíveis
horariosDisponiveis = array ['09:00', '09:30', ...]
```

---

### 📌 FUNÇÕES POR CATEGORIA

#### 🔐 **AUTENTICAÇÃO E ADMIN**

**`abrirPainelAdmin()`**
- Abre o modal do painel administrativo
- Verifica se já está logado
- Se sim, mostra área admin; se não, mostra login

**`fecharPainelAdmin()`**
- Fecha o modal do painel admin

**`fazerLoginAdmin(event)`**
- Valida usuário e senha
- Salva estado de login no localStorage
- Mostra área administrativa

**`mostrarAreaAdmin()`**
- Esconde tela de login
- Mostra área administrativa
- Carrega dados de todas as abas

**`fazerLogoutAdmin()`**
- Remove estado de login
- Volta para tela de login
- Fecha o painel

**`trocarTab(tab)`**
- Troca entre as abas do admin
- Tabs: galeria, servicos, promocoes, localizacao, agendamentos

---

#### 📸 **GERENCIAMENTO DE GALERIA**

**`previewFoto(event)`**
- Mostra preview da foto selecionada
- Converte arquivo para exibição

**`adicionarFoto(event)`**
- Adiciona nova foto à galeria
- Converte imagem para Base64
- Salva no localStorage
- Atualiza galeria no site

**`removerFoto(id)`**
- Remove foto da galeria
- Atualiza localStorage
- Recarrega galeria

**`salvarGaleria()`**
- Salva array de fotos no localStorage

**`carregarGaleria()`**
- Carrega fotos do localStorage
- Renderiza na seção de galeria do site
- Cria elementos HTML dinamicamente

**`carregarFotosAdmin()`**
- Carrega fotos na área admin
- Mostra botões de gerenciamento

---

#### ✂️ **GERENCIAMENTO DE SERVIÇOS**

**`adicionarServico(event)`**
- Cria novo serviço
- Salva no localStorage
- Atualiza site e select de agendamento

**`editarServico(id)`**
- Permite editar preço do serviço
- Usa prompt para nova entrada
- Atualiza localStorage e site

**`removerServico(id)`**
- Remove serviço
- Confirma com usuário
- Atualiza tudo

**`destacarServico(id)`**
- Define serviço como "Mais Popular"
- Remove destaque dos outros
- Adiciona badge especial

**`salvarServicos()`**
- Salva array de serviços no localStorage

**`carregarServicos()`**
- Renderiza cards de serviços no site
- Aplica estilos especiais ao destacado

**`carregarServicosAdmin()`**
- Lista serviços na área admin
- Mostra botões de ação

**`atualizarSelectServicos()`**
- Atualiza dropdown de serviços no formulário
- Mantém seleção atual se existir

**`selecionarServico(nome, preco)`**
- Pré-seleciona serviço ao clicar no card
- Faz scroll suave para agendamento
- Preenche dados do agendamento

---

#### 🏷️ **GERENCIAMENTO DE PROMOÇÕES**

**`adicionarPromocao(event)`**
- Cria nova promoção
- Define período de validade
- Salva no localStorage

**`togglePromocao(id)`**
- Ativa/desativa promoção
- Atualiza banner no site

**`removerPromocao(id)`**
- Remove promoção
- Atualiza localStorage

**`salvarPromocoes()`**
- Salva array de promoções no localStorage

**`verificarPromocoes()`**
- Verifica se há promoção ativa hoje
- Mostra/esconde banner no topo
- Aplica dados da promoção

**`carregarPromocoesAdmin()`**
- Lista promoções na área admin
- Mostra status (ativa/expirada)
- Botões de gerenciamento

---

#### 📅 **SISTEMA DE AGENDAMENTO**

**`carregarHorarios(dataSelecionada)`**
- Carrega horários disponíveis para a data
- Marca horários ocupados
- Renderiza grade de botões

**`selecionarHorario(horario, elemento)`**
- Seleciona horário clicado
- Remove seleção anterior
- Atualiza agendamento atual

**`verificarResumo()`**
- Verifica se todos os dados estão preenchidos
- Mostra resumo do agendamento
- Exibe opções de pagamento

**`selecionarPagamento(tipo)`**
- Seleciona forma de pagamento
- Habilita botão de confirmar

**`mostrarModalPagamento(nome, telefone)`**
- Mostra modal de confirmação
- Exibe dados do agendamento
- Mostra informações de pagamento (PIX/Cartão/Dinheiro)
- Adiciona horário aos ocupados

**`copiarChavePix()`**
- Copia chave PIX para clipboard

**`fecharModal()`**
- Fecha modal de pagamento

**`formatarData(data)`**
- Converte data de YYYY-MM-DD para DD/MM/YYYY

---

#### 📍 **GERENCIAMENTO DE LOCALIZAÇÃO**

**`salvarLocalizacao(event)`**
- Salva dados de endereço
- Atualiza localStorage
- Recarrega localização no site

**`carregarLocalizacao()`**
- Carrega endereço do localStorage
- Atualiza elementos no site
- Preenche formulário admin

**`atualizarPreviewLocalizacao()`**
- Mostra preview do endereço no admin

**`abrirNoMaps()`**
- Abre Google Maps em nova aba
- Usa link configurado no admin

---

#### 📋 **GERENCIAMENTO DE AGENDAMENTOS (ADMIN)**

**`carregarAgendamentosAdmin()`**
- Lista todos os horários ocupados
- Agrupa por data
- Mostra botão para liberar

**`liberarHorario(data, horario)`**
- Remove horário dos ocupados
- Confirma com usuário
- Atualiza lista

---

#### 🎨 **INTERFACE E UX**

**`toggleMenu()`**
- Abre/fecha menu mobile
- Adiciona classe 'active'

**`window.addEventListener('scroll')`**
- Adiciona classe 'scrolled' ao header
- Muda estilo ao rolar página

**Máscara de Telefone**
- Formata automaticamente: (00) 00000-0000

**Máscara de CEP**
- Formata automaticamente: 00000-000

**Data Mínima**
- Define data mínima como hoje
- Impede agendamento no passado

**Fechar Menu ao Clicar**
- Fecha menu mobile ao clicar em link

---

### 📌 EVENTOS DO DOCUMENTO

```javascript
// Ao carregar página
DOMContentLoaded:
  - carregarGaleria()
  - carregarServicos()
  - verificarPromocoes()
  - carregarLocalizacao()
  - Configurar data mínima
  - Adicionar listeners de máscaras

// Ao rolar página
window.scroll:
  - Adicionar/remover classe 'scrolled' no header

// Ao mudar data
input#data.change:
  - carregarHorarios(data)

// Ao mudar serviço
select#servico.change:
  - verificarResumo()

// Ao submeter formulário
form#formAgendamento.submit:
  - Validar dados
  - mostrarModalPagamento()

// Clicar fora do modal
window.click:
  - Fechar modal se clicar no fundo
```

---

## 💾 ARMAZENAMENTO (localStorage)

### Chaves Utilizadas:

```javascript
'adminLogado'           // boolean - Estado de login
'galeriaFotos'          // array - Fotos da galeria
'servicosDisponiveis'   // array - Serviços cadastrados
'promocoesAtivas'       // array - Promoções criadas
'dadosLocalizacao'      // object - Endereço e mapa
```

### Estrutura dos Dados:

**galeriaFotos:**
```javascript
[{
  id: timestamp,
  url: 'data:image/jpeg;base64,...',
  titulo: 'Nome do Corte',
  descricao: 'Descrição',
  tag: 'Popular'
}]
```

**servicosDisponiveis:**
```javascript
[{
  id: timestamp,
  nome: 'Corte Executivo',
  preco: 50,
  duracao: 40,
  icone: 'fa-cut',
  descricao: 'Descrição do serviço',
  inclusos: ['Item 1', 'Item 2'],
  destaque: false
}]
```

**promocoesAtivas:**
```javascript
[{
  id: timestamp,
  titulo: 'Black Friday',
  desconto: 20,
  cor: '#ff6b6b',
  inicio: '2024-11-20',
  fim: '2024-11-30',
  descricao: 'Descrição',
  ativa: true
}]
```

**dadosLocalizacao:**
```javascript
{
  rua: 'Rua Exemplo, 123',
  bairro: 'Centro',
  cidade: 'Teresina',
  estado: 'PI',
  cep: '64000-000',
  linkMaps: 'https://maps.google.com/...',
  embedMapa: '<iframe src="..."></iframe>'
}
```

---

## 🔧 MANUTENÇÃO E CUSTOMIZAÇÃO

### Para Alterar Cores:
- Edite as variáveis CSS no início do `style.css` (linhas 1-15)

### Para Adicionar Nova Seção:
1. Adicione HTML no `index.html`
2. Crie estilos no `style.css`
3. Adicione link no menu de navegação

### Para Alterar Horários Disponíveis:
- Edite o array `horariosDisponiveis` no `scripty.js` (linha ~10)

### Para Alterar Credenciais Admin:
- Edite `ADMIN_CREDENTIALS` no `scripty.js` (linhas 3-6)

### Para Adicionar Novo Ícone de Serviço:
- Adicione opção no select `iconeServico` no HTML
- Use ícones do Font Awesome 6.4.0

---

## 🐛 TROUBLESHOOTING

**Fotos não aparecem após upload:**
- Verifique se o navegador suporta localStorage
- Tamanho máximo: ~5MB por foto (limitação do Base64)

**Horários não bloqueiam:**
- Verifique se a data está no formato correto (YYYY-MM-DD)
- Limpe o localStorage se necessário

**Mapa não carrega:**
- Verifique se o código embed está correto
- Teste o link do Google Maps separadamente

**Admin não loga:**
- Verifique credenciais no `scripty.js`
- Limpe cache do navegador

---

## 📞 SUPORTE

Para dúvidas ou problemas:
1. Verifique esta documentação
2. Confira o arquivo ADMIN-INFO.txt
3. Revise os comentários no código
4. Teste em modo de desenvolvedor do navegador (F12)

---

**Última atualização:** Fevereiro 2026
**Versão:** 1.0
**Desenvolvido para:** MDK Barber
