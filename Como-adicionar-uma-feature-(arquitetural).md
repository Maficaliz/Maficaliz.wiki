# 🏗 **Arquitetura do Projeto**

Este projeto utiliza uma **Arquitetura Hexagonal** com microcomponentes no React, separando o núcleo da aplicação da interface gráfica. A organização visa manter o código modular e reutilizável.

## 🌐 **Estrutura de Diretórios**

```
📁 App (Diretório raiz do projeto)
└── 📁 src
    ├── 📁 assets
    │   ├── 📁 flags (Arquivos de bandeiras e imagens)
    │   └── 📁 lang (Definição de folhas de idiomas em JSON)
    │
    ├── 📁 contexts (Definição de contextos React para gerenciamento de estado)
    │
    ├── 📁 core (Núcleo da aplicação, sem dependências de frameworks)
    │   ├── 📁 classes (Definições de classes de domínio)
    │   ├── 📁 ports (Interfaces e contratos de entrada/saída)
    │   └── 📁 types (Definição de tipos e modelos de dados)
    │
    ├── 📁 middleware (Adaptadores para traduzir o núcleo para o React)
    │
    ├── 📁 components (Componentes globais padronizados e reutilizáveis)
    │
    ├── 📁 pages (Local para microcomponentes específicos de cada página)
    │   ├── 📁 example
    │   │   ├── 📁 ui (Definição da parte visual da página)
    │   │   ├── 📁 components (Combinação da parte visual com funcionalidade)
    │   │   ├── 📁 hooks (Funções, hooks e serviços necessários para a página)
    │   │   └── example.tsx (Página exportada para o router)
    │   │
    │   ├── 📁 money
    │   │   └── money.tsx (Definição da página de dinheiro)
    │   │
    │   └── 📁 tests (Testes locais manuais, não automatizados)
    │       ├── langTest.tsx
    │       └── sandbox.tsx
    │
    ├── contextManager.tsx (Fachada central para gerenciar contextos)
    │
    ├── index.tsx (Ponto de entrada do React para renderização)
    │
    ├── routes.tsx (Configuração de rotas de navegação)
    │
    └── vite-env.d.ts (Configuração de tipos para o Vite)
```

---

## 🔍 **Descrição das Pastas**

### 1. **📁 assets**  
Diretório para arquivos estáticos como imagens e arquivos de idiomas.

### 2. **📁 contexts**  
Centraliza a definição de contextos para o gerenciamento de estado no React.

### 3. **📁 core**  
O núcleo da aplicação, escrito de forma agnóstica a frameworks, contendo:  
- `classes`: Classes de domínio.  
- `ports`: Interfaces de comunicação.  
- `types`: Tipos e modelos de dados.

### 4. **📁 middleware**  
Adaptadores para conectar o núcleo da aplicação ao framework React.

### 5. **📁 components**  
Componentes globais reutilizáveis e padronizados.

### 6. **📁 pages**  
Organiza as páginas da aplicação em microcomponentes:  
- `ui`: Parte visual.  
- `components`: Combinação de visual e funcionalidade.  
- `hooks`: Funções e serviços para a página.  
- `example.tsx`: Página principal exportada para o roteador.

### 7. **📁 tests**  
Contém páginas para testes manuais, como `langTest.tsx` e `sandbox.tsx`.

### 8. **Arquivos de Configuração**  
- `contextManager.tsx`: Centraliza e empacota os contextos.  
- `index.tsx`: Ponto de entrada para iniciar a aplicação.  
- `routes.tsx`: Configura as rotas de navegação.  
- `vite-env.d.ts`: Tipagem para o ambiente do Vite.
