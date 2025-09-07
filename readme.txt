---

## 📄 Documentação do Código HTML  
**Projeto:** Site institucional da empresa **JI Jardinagem & Paisagismo**  
**Desenvolvido por:** Gleice Avelino  
**Finalidade:** Apresentar os serviços da empresa, portfólio de clientes e facilitar o contato comercial.

---

### 🧱 Estrutura Geral do Documento

```html
<!DOCTYPE html>         → Define o tipo de documento como HTML5
<html lang="br">        → Define o idioma principal como portugues
<head>...</head>        → Contém metadados e links externos
<body>...</body>        → Contém todo o conteúdo visível do site
```

---

### 🧠 `<head>` — Metadados e Configurações

- `<meta charset="UTF-8">`  
  Define a codificação de caracteres como UTF-8 (suporte a acentos e símbolos).

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`  
  Garante que o site seja responsivo em dispositivos móveis.

- `<meta name="description" ...>`  
  Melhora o SEO com uma descrição clara do site.

- `<link rel="stylesheet" href="styles.css">`  
  Importa o arquivo de estilos CSS externo.

- `<title>`  
  Define o título da aba do navegador.

---

### 🧭 `<header>` — Cabeçalho e Navegação

- Contém o nome da empresa como logotipo.
- Menu de navegação com links internos:
  - `#destaque` → Início
  - `#servicos` → Serviços
  - `#clientes` → Portfólio

---

### 🌟 `<section id="destaque">` — Apresentação

- Título principal com chamada de impacto.
- Texto explicativo sobre a empresa.
- Botão de ação com link para WhatsApp:
  ```html
  <button class="btn" aria-label="Solicite seu orçamento pelo WhatsApp">
  ```

- Imagem da empresa com `alt` descritivo para acessibilidade.

---

### 🛠️ `<section id="servicos">` — Diferenciais

- Título da seção: “Nossos Diferenciais”
- Três cards com ícones e descrições:
  1. Jardinagem com Personalização Total
  2. Manutenção Técnica com Equipe Especializada
  3. Paisagismo com Acabamento Sofisticado

---

### 👥 `<section id="clientes">` — Portfólio

- Título: “Nossos Clientes”
- Três cards com:
  - Imagem do projeto
  - Nome do cliente
  - Avaliação com estrelas
  - Depoimento

---

### 📞 `<section id="act">` — Chamada para Ação

- Título: “Pronto para transformar seu jardim?”
- Texto motivacional
- Botão para solicitar orçamento via WhatsApp

---

### 📍 `<footer>` — Rodapé

- Informações de contato:
  - Endereço completo
  - Telefone
- Direitos autorais e crédito de desenvolvimento

---

### ♿ Acessibilidade Implementada

- Imagens com `alt` descritivo
- Botões com `aria-label`
- Rodapé com `role="contentinfo"`
- Estrutura semântica clara com `<section>`, `<header>`, `<footer>`

---

### ✅ Sugestões Futuras

- Adicionar formulário de contato direto
- Incluir mapa interativo com localização
- Criar blog com dicas de jardinagem
- Otimizar imagens para carregamento mais rápido

---

