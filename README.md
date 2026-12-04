# Trocabook Mobile

O **Trocabook** é uma plataforma multiplataforma (**Web e Mobile**) criada por alunos do curso de **Desenvolvimento de Software Multiplataforma** da **Fatec Diadema** para a troca e venda de livros usados. A solução aproxima leitores, facilita negociações e incentiva o acesso à leitura por meio da reutilização consciente de exemplares, promovendo economia circular e reduzindo o desperdício de recursos naturais.

## Alinhamento com a ODS 12 (Agenda 2030 da ONU)

<img src="https://github.com/user-attachments/assets/ae96e654-7c43-441f-bb4c-50ed3c802a7d" alt="ODS 12" width="130" height="130">

O **Trocabook** está alinhado ao **Objetivo de Desenvolvimento Sustentável 12 (ODS 12 – Consumo e Produção Responsáveis)** da Agenda 2030 da ONU. Ao prolongar o ciclo de vida dos livros e incentivar a troca e a venda de exemplares usados, o projeto contribui para uma produção e um consumo mais responsáveis, além da redução do descarte precoce de materiais impressos.

---

## Demonstração da Plataforma

[![Assistir à demonstração do Trocabook Mobile](https://img.youtube.com/vi/nK5F7zOjxrE/maxresdefault.jpg)](https://youtu.be/nK5F7zOjxrE)

[Assistir ao vídeo de demonstração no YouTube](https://youtu.be/nK5F7zOjxrE)

---

## Arquitetura e Ecossistema

O Trocabook adota uma arquitetura distribuída em camadas e microsserviços. A aplicação Web e o aplicativo Android compartilham persistência no Google Firebase/Firestore e se integram a serviços especializados por APIs REST:

- **Aplicação Web Principal (`Trocabook-web`):** Interface em Java 21, Spring Boot e Thymeleaf, responsável pela experiência Web e pela integração com os componentes do ecossistema.
- **Aplicativo Mobile Android (`Trocabook-mobile`):** Cliente nativo em Java/XML com Android Studio, responsável pelas telas, autenticação, anúncios, negociações e chat no Android.
- **Backend Central e Persistência:** Google Firebase Authentication e Cloud Firestore para identidade e dados compartilhados da plataforma.
- **Microsserviço de Chat:** Comunicação independente com o aplicativo por meio de API REST; o mobile permite enviar, consultar, editar e excluir mensagens.
- **Integrações Bibliográficas e IA:** Busca de metadados pela Google Books API, com auxiliares locais e geração de descrição/busca semântica por Groq IA.

### Repositórios Relacionados

| Componente | Repositório |
| :--- | :--- |
| **Aplicação Web** | [Viniacamp/Trocabook-web](https://github.com/Viniacamp/Trocabook-web) |
| **Aplicativo Mobile Android** | [Viniacamp/Trocabook-mobile](https://github.com/Viniacamp/Trocabook-mobile) |
| **Microsserviço de Chat** | [PedroAmaralMa/TrocabookChatService](https://github.com/PedroAmaralMa/TrocabookChatService) |
| **Documentação Técnica** | [PedroAmaralMa/trocabook-docs](https://github.com/PedroAmaralMa/trocabook-docs) |

---

## Estrutura do Projeto

```text
Trocabook-mobile/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/br/gov/sp/cps/trocabook/
│   │   │   │   ├── adapter/        # Adaptação de respostas da Google Books API
│   │   │   │   ├── model/          # Entidades e DTOs do domínio do aplicativo
│   │   │   │   ├── repository/     # Acesso a dados no Firebase/Firestore
│   │   │   │   ├── service/        # Regras de negócio e integrações REST/Firebase
│   │   │   │   ├── ui/activities/  # Telas e fluxos da aplicação Android
│   │   │   │   ├── ui/adapters/    # Adaptadores dos componentes de lista
│   │   │   │   └── util/           # Utilitários compartilhados de interface e dados
│   │   │   ├── res/                # Layouts XML, estilos, strings, imagens e fontes
│   │   │   ├── assets/perfil/      # Recursos locais utilizados pelo aplicativo
│   │   │   └── AndroidManifest.xml # Declaração de permissões, serviços e activities
│   │   ├── test/                   # Testes unitários locais com JUnit
│   │   └── androidTest/            # Testes instrumentados com AndroidX Test/Espresso
│   └── build.gradle                # Configurações, SDK e dependências do módulo app
├── gradle/
│   └── libs.versions.toml          # Catálogo centralizado de versões e dependências
├── build.gradle                    # Configuração comum do projeto Gradle
├── settings.gradle                 # Inclusão e identificação dos módulos Gradle
└── gradle.properties               # Propriedades globais da compilação
```

---

## Stack Tecnológica

[![Tecnologias do Aplicativo Mobile](https://skillicons.dev/icons?i=androidstudio,java,gradle,firebase,xml&theme=light)](https://skillicons.dev)

- **Mobile:** Android nativo, Java 17 e XML
- **Interface:** AndroidX AppCompat, Material Design, ConstraintLayout e RecyclerView
- **Autenticação:** Firebase Authentication, Google Sign-In/Credential Manager e verificação por telefone
- **Persistência:** Google Cloud Firestore
- **Comunicação:** Retrofit, Gson, REST e Firebase Cloud Messaging
- **Integrações:** Google Books API e Groq API
- **Recursos Visuais:** Glide, AndroidSVG e fontes/manuais locais
- **Construção:** Gradle 9 e Android Gradle Plugin
- **Testes:** JUnit 4, AndroidX Test JUnit e Espresso

---

## Principais Funcionalidades

- **Cadastro e Login:** Autenticação com e-mail e senha, conta Google, verificação de e-mail/SMS e recuperação de senha.
- **Segurança no Dispositivo:** Suporte à autenticação biométrica e gerenciamento de sessão do usuário.
- **Catálogo de Livros:** Consulta de livros, busca, visualização de detalhes e navegação pelos anúncios ativos.
- **Cadastro Automatizado de Livros:** Pesquisa de metadados, título, autores, categorias e capa pela Google Books API.
- **Cadastro Manual:** Inclusão de livros e anúncios informados diretamente pelo usuário.
- **Gestão de Anúncios:** Criação, edição, exclusão e finalização de anúncios para troca, venda ou ambos.
- **Meus Livros:** Administração dos livros e anúncios associados ao usuário autenticado.
- **Negociações:** Fluxo de propostas entre leitores interessados em trocar ou comprar livros.
- **Chat:** Consulta e envio de mensagens, além da edição e exclusão de mensagens por meio do microsserviço de chat.
- **Notificações:** Registro de tokens FCM e entrega de notificações pelo Firebase Cloud Messaging.
- **Assistência por IA:** Identificação de títulos, expansão semântica de pesquisas e geração de descrições de anúncios com Groq, com fallbacks locais.
- **Perfis e Interações:** Visualização de perfis negociadores e registro de interações entre usuários e anúncios.

---

## Requisitos e Execução

- Android Studio atualizado
- JDK 17
- SDK Android 36
- Dispositivo ou emulador com Android 7.0 (API 24) ou superior
- Arquivo `google-services.json` válido no diretório `app/`
- Configurações locais em `local.properties`: `GOOGLE_CLIENT_ID`, `GOOGLE_API_KEY` e, opcionalmente, `GROQ_API_KEY`

Após configurar o projeto no Android Studio, sincronize o Gradle e execute o módulo `app`.

```powershell
.\gradlew.bat assembleDebug
```

---

## Qualidade e Testes

O projeto mantém testes unitários em `app/src/test` e testes instrumentados em `app/src/androidTest`. Os testes podem ser executados pelo Android Studio ou pela linha de comando:

```powershell
.\gradlew.bat test
.\gradlew.bat connectedAndroidTest
```

---

## Documentação

A documentação técnica do ecossistema, incluindo requisitos, arquitetura, decisões arquiteturais, instalação e integração dos componentes, está disponível em:

- [PedroAmaralMa/trocabook-docs](https://github.com/PedroAmaralMa/trocabook-docs)

---

## Equipe, Membros Anteriores e Auxiliadores

### Equipe

- **Pedro Amaral Machado** — https://github.com/PedroAmaralMa
- **Rafaela Lima Rodrigues** — https://github.com/rafaela-lr
- **Thyago de Sousa Gonçalves** — https://github.com/thyago-sousa
- **Vinicius Soares de Almeida** — https://github.com/Viniacamp

### Membros anteriores

- Maria Clara Cavalcante
- Pedro Lucas de Faria Cardoso *(idealizador do Design System e logotipo da plataforma)*
- Wellington Barbosa da Silva

### Auxiliadores

- Bruno Zolotareff dos Santos
- Carlos Ronny de Sousa
- Edson Saraiva de Almeida
- Evandro Francisco Lima Santos
- Leandro Reginaldo
- Lucio Nunes Lira
- Marco Antonio Tomé
- Marcos Vasconcelos de Oliveira
- Patricia Gallo de França
- Rafael Guem Murakami
- Renan Rodrigues Mendes
