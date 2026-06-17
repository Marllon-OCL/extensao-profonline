# Faltosos Seduc

Extensão para Google Chrome desenvolvida para automatizar o processo de registro de faltas no sistema Professor Online da SEDUC-CE, integrando informações provenientes de uma API externa de controle de frequência.

## Sobre o Projeto

O Faltosos Seduc foi criado para reduzir o tempo gasto pelos professores no lançamento manual de faltas, permitindo a sincronização automática entre registros de frequência e o sistema Professor Online.

A extensão identifica a turma selecionada, consulta uma API de frequência e auxilia no preenchimento das informações diretamente na plataforma da SEDUC.

## Funcionalidades

- Integração com o Professor Online.
- Carregamento automático de turmas.
- Consulta de alunos faltosos por turma.
- Interface simples através de popup.
- Comunicação com API externa.
- Automação do lançamento de frequência.
- Compatível com Google Chrome (Manifest V3).

## Tecnologias Utilizadas

### Front-end da Extensão

- HTML5
- CSS3
- JavaScript Vanilla

### APIs e Integrações

- Chrome Extension API
- Chrome Storage API
- Chrome Scripting API
- Fetch API

### Ambiente

- Google Chrome
- Professor Online SEDUC-CE

## Estrutura do Projeto

```text
extension/
│
├── content/
│   ├── manifest.json
│   ├── config.js
│   └── content.js
│
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
│
├── icons/
│   ├── icon32.png
│   ├── icon48.png
│   └── icon128.png
│
└── .gitignore
```

## Arquivos Principais

### manifest.json

Responsável pela configuração da extensão:

- Permissões utilizadas.
- Domínios permitidos.
- Scripts carregados.
- Popup principal.
- Ícones da extensão.

### config.js

Define a URL base da API utilizada pela extensão.

Exemplo:

```javascript
const CONFIG = {
  API_BASE: "https://biometriaafs.onrender.com"
};
```

### content.js

Script principal responsável por:

- Detectar páginas do Professor Online.
- Consultar a API.
- Carregar turmas.
- Carregar faltosos.
- Inserir informações automaticamente na página.

### popup.js

Gerencia a interface da extensão:

- Verifica se o usuário está no Professor Online.
- Inicializa o sistema.
- Injeta os scripts necessários.
- Exibe mensagens de status.

## Instalação

### 1. Clonar o Repositório

```bash
git clone https://github.com/Marllon-OCL/extensao-profonline.git
```

### 2. Abrir o Chrome

Acesse:

```text
chrome://extensions
```

### 3. Ativar o Modo Desenvolvedor

Habilite:

```text
Modo do desenvolvedor
```

### 4. Carregar Extensão

Clique em:

```text
Carregar sem compactação
```

Selecione a pasta:

```text
extension
```

## Como Utilizar

1. Faça login no Professor Online.
2. Navegue até a tela de frequência.
3. Clique no ícone da extensão.
4. Pressione **Inicializar Sistema**.
5. Aguarde o carregamento das turmas.
6. Selecione a turma desejada.
7. Execute o preenchimento automático das faltas.

## Permissões Utilizadas

| Permissão | Finalidade |
|------------|------------|
| storage | Armazenamento local |
| activeTab | Acesso à aba ativa |
| scripting | Injeção de scripts |

## URLs Permitidas

### Professor Online

```text
https://professor.seduc.ce.gov.br/*
```

### API

```text
https://biometriaafs.onrender.com/*
```

### Desenvolvimento

```text
http://localhost:3000/*
http://localhost/*
http://127.0.0.1/*
```

## Segurança

A extensão atua apenas nos domínios autorizados definidos no arquivo `manifest.json`.

Nenhuma informação é compartilhada fora dos serviços configurados.

## Melhorias Futuras

- Histórico de execuções.
- Relatórios de frequência.
- Dashboard de acompanhamento.
- Sincronização em tempo real.
- Suporte para múltiplas escolas.
- Configuração de API diretamente pelo popup.

## Autor

**João Marllon Oliveira Costa Lessa**

GitHub:

:contentReference[oaicite:0]{index=0}

## Licença

Este projeto foi desenvolvido para fins educacionais e de apoio à gestão escolar.
