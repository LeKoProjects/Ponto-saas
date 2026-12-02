# Ponto SaaS: ponto eletrônico para pequenas empresas

Sistema de **controle de ponto eletrônico REP-P** (Portaria MTP nº 671/2021) em formato SaaS, feito para empresas de 5 a 50 funcionários: clínicas, restaurantes, comércio.

O colaborador bate o ponto **pelo celular, em 2 toques**. O RH acompanha **quem está trabalhando agora**, trata as pendências, fecha o **espelho do mês** e entrega o arquivo para o contador e o **AFD assinado** para a fiscalização.

<p align="center">
  <img src="docs/img/painel-agora.png" alt="Painel: quem está trabalhando agora" width="720">
  &nbsp;
  <img src="docs/img/app-ponto.png" alt="App do colaborador: bater o ponto" width="200">
</p>

> ⚠️ **Situação:** MVP funcional em desenvolvimento. A arquitetura segue a Portaria 671/2021 (marcação imutável, NSR, hash encadeado, comprovante, hora do servidor); o que falta para vender com valor legal está em [docs/ROADMAP.md](docs/ROADMAP.md).

## Sumário

- [Como funciona](#como-funciona)
- [App do colaborador](#app-do-colaborador)
- [Painel do RH e gestores](#painel-do-rh-e-gestores)
- [Conformidade com a Portaria 671](#conformidade-com-a-portaria-671)
- [Stack e arquitetura](#stack-e-arquitetura)
- [Como rodar](#como-rodar)
- [Testes](#testes)
- [API da PWA](#api-da-pwa)
- [Documentação](#documentação)

## Como funciona

```
 Colaborador (celular)            Servidor                         RH / dono / gestor (painel)
 ─────────────────────            ────────                         ───────────────────────────
 1º login no aparelho ─────────▶  pedido de liberação  ─────────▶  libera o aparelho
 toca "Registrar ponto" ───────▶  hora do servidor + NSR + hash ─▶ aparece em "Agora"
 recebe comprovante ◀──────────   comprovante na tela e e-mail
 pede ajuste (esqueceu) ───────▶  pendente ─────────────────────▶  aprova ou rejeita
                                  espelho do mês ───────────────▶  PDF, CSV p/ contador, AFD assinado
```

- **Multiempresa:** um banco só, cada empresa isolada por `company_id`.
- **Perfis:** admin do SaaS, dono, RH, gestor (vê só as próprias equipes) e colaborador.
- **A marcação nunca é alterada.** Correções viram *tratamentos* com justificativa e auditoria; o espelho mostra o original riscado.

## App do colaborador

PWA (instala no celular como app) em Vue 3. Um botão grande que já sabe a próxima marcação (entrada, início e fim do intervalo, saída).

<table>
  <tr>
    <td align="center"><img src="docs/img/app-login.png" width="200"><br><sub>Login</sub></td>
    <td align="center"><img src="docs/img/app-aguardando.png" width="200"><br><sub>Aparelho aguardando o RH</sub></td>
    <td align="center"><img src="docs/img/app-ponto.png" width="200"><br><sub>Bater o ponto</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/img/app-comprovante.png" width="200"><br><sub>Comprovante (NSR e hash)</sub></td>
    <td align="center"><img src="docs/img/app-espelho.png" width="200"><br><sub>Espelho em calendário</sub></td>
    <td align="center"><img src="docs/img/app-configuracoes.png" width="200"><br><sub>Configurações</sub></td>
  </tr>
</table>

- **Um aparelho por colaborador:** no primeiro login o pedido vai para o RH; liberar um aparelho desconecta os outros.
- **Comprovante** na tela e por e-mail: data, hora, NSR, CNPJ, empregador, trabalhador, CPF e hash.
- **Espelho do mês** em calendário, com feriados, faltas e ajustes pendentes, e download em PDF.
- **Pedido de ajuste** (incluir, desconsiderar ou alterar uma batida) com justificativa.
- **GPS** quando a empresa exige; com locais cadastrados, só aceita a batida dentro do raio.
- **Biometria do celular** (WebAuthn/passkey): digital ou rosto, presa ao aparelho liberado. A biometria nunca sai do celular.
- Tema claro/escuro e "esqueci minha senha".

## Painel do RH e gestores

Laravel + Inertia + Vue 3 + Bootstrap 5.

**Agora:** quem está trabalhando, em intervalo, atrasado ou ausente, por equipe (imagem no topo).

**Espelho de ponto:** previsto × trabalhado, horas extras 50%/100%, atraso, faltante e adicional noturno, dia a dia. Exporta PDF e CSV para o contador; tratamentos lançados direto no espelho.

![Espelho de ponto](docs/img/painel-espelho.png)

**Ajustes e aparelhos:** pedidos do app chegam pendentes, com contador no menu; um clique aprova ou rejeita.

<p>
  <img src="docs/img/painel-ajustes.png" alt="Ajustes pendentes" width="49%">
  <img src="docs/img/painel-aparelhos.png" alt="Aparelhos aguardando liberação" width="49%">
</p>

**Relatórios:** intervalo de almoço (CLT art. 71), batidas fora do local, batidas a conferir (faltas, marcações ímpares, interjornada < 11 h, mais de 2 h extras…), resumo de horas, atrasos e faltas, horas extras e noturno, ajustes. Cada um com visão geral e individual, em CSV e PDF.

![Relatórios](docs/img/painel-relatorios.png)

**Cadastros e fiscal:** funcionários, jornadas, equipes, locais permitidos, logo da empresa, trilha de auditoria e **Arquivos fiscais** (AFD com assinatura `.p7s`).

<p>
  <img src="docs/img/painel-funcionarios.png" alt="Funcionários" width="49%">
  <img src="docs/img/painel-arquivos-fiscais.png" alt="Arquivos fiscais" width="49%">
</p>

## Conformidade com a Portaria 671

| Requisito | Como |
| --- | --- |
| Marcação imutável | `time_entries` só aceita INSERT: o model recusa e um trigger do Postgres (`ponto_prevent_modification`) bloqueia UPDATE/DELETE. Vale também para `audit_logs`. |
| Correções | Só como tratamento (`time_adjustments`), com justificativa, aprovação e auditoria. |
| NSR por empregador | Sequência própria por empresa, com `SELECT … FOR UPDATE`. |
| Hash encadeado | `sha256(prev_hash \| employee_id \| nsr \| marked_at)`; `php artisan ponto:verificar-cadeia` roda todo dia. |
| Hora | Sempre a do servidor (`America/Bahia`); o horário do celular é ignorado. |
| Comprovante | Na tela e por e-mail (fila). |
| AFD | Leiaute 003, ISO-8859-1, com assinatura destacada CAdES-BES (OpenSSL 3.2+) ou CMS. A senha do certificado é digitada a cada exportação e nunca salva. |
| Auditoria | Antes/depois de toda ação do RH e do admin. |

## Stack e arquitetura

| Camada | Escolha |
| --- | --- |
| Backend | Laravel 12, Sanctum (token do app), Form Requests, Services, Resources |
| Banco | PostgreSQL 16, multiempresa em banco único (`company_id` + global scope) |
| Fila/cache | Redis + Horizon (e-mails) |
| Painel | Inertia + Vue 3 + Bootstrap 5 |
| App | Vue 3 + vite-plugin-pwa |
| PDF | barryvdh/laravel-dompdf |
| Biometria | WebAuthn (`lbuchs/webauthn`) |
| Testes | Pest, CI no GitHub Actions (Pint + Pest + build da PWA) |

```
ponto-saas/
├── ponto-api/          Laravel 12: API REST + painel (Inertia + Vue 3)
│   └── app/Services/   regras de negócio: batida/NSR/hash, cálculo de horas, espelho, relatórios, AFD, aparelhos
├── ponto-pwa/          app do colaborador (Vue 3 + Vite PWA)
├── docker/             Dockerfile PHP, nginx, init do Postgres, backup
├── docker-compose.yml  nginx, php-fpm, postgres, redis, worker, scheduler, mailpit, pwa
└── docs/               roadmap, configuração de produção, imagens
```

## Como rodar

### Com Docker (recomendado)

Pré-requisito: Docker Desktop.

```bash
cp ponto-api/.env.example ponto-api/.env
docker compose run --rm assets                      # compila o CSS/JS do painel
docker compose up -d --build                        # painel, API, fila, agendador, Postgres, Redis, Mailpit
docker compose exec php php artisan key:generate    # se o APP_KEY estiver vazio
docker compose exec php php artisan migrate --seed  # banco + dados de demonstração
docker compose --profile pwa up -d pwa              # app do colaborador
```

### Sem Docker para o PHP

Pré-requisitos: PHP 8.2+ (com `pdo_pgsql`), Composer, Node 22 e Docker para o banco.

```bash
docker compose up -d postgres redis mailpit

cd ponto-api
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate --seed
npm install && npm run build
php artisan serve                 # http://localhost:8000
php artisan queue:work            # outro terminal: e-mails

cd ../ponto-pwa
cp .env.example .env
npm install
npm run dev                       # http://localhost:5173
```

| Serviço | Endereço |
| --- | --- |
| Painel + API | http://localhost:8000 (API em `/api`) |
| App do colaborador | http://localhost:5173 |
| E-mails (Mailpit) | http://localhost:8025 |
| Postgres | `127.0.0.1:5433`, banco/usuário/senha `ponto` |

Pelo celular na mesma rede, abra `http://IP-DO-COMPUTADOR:5173`. A biometria só funciona em HTTPS (ou `localhost`).

### Usuários de demonstração (senha `password`)

| E-mail | Perfil | Onde |
| --- | --- | --- |
| `admin@ponto.test` | Admin do SaaS | Painel |
| `dono@clinica.test` | Dono da Clínica Bem Estar | Painel |
| `rh@clinica.test` | RH da clínica | Painel |
| `ana@clinica.test` | Colaboradora | App |
| `dono@restaurante.test` | Dono do Restaurante Sabor Baiano | Painel |

O colaborador só entra no app depois que o RH libera o aparelho em **Painel → Aparelhos**.

Extras: `php artisan ponto:certificado-teste` gera um certificado de teste para assinar o AFD (senha `teste123`, sem valor legal) e `php artisan storage:link` publica as logos.

## Testes

```bash
cd ponto-api
php artisan test          # ou: docker compose exec php php artisan test
```

Os testes usam sempre o banco `ponto_test` (há uma trava contra rodar no banco de desenvolvimento). Cobrem isolamento entre empresas, NSR sem duplicidade sob concorrência, cadeia de hash, bloqueio de UPDATE/DELETE no Postgres, rate limit, cálculo de horas (tolerância, extras, noturno, feriado), espelho/PDF/CSV, relatórios, aparelhos e biometria.

## API da PWA

Todas as rotas usam `POST` e `Authorization: Bearer <token>`.

| Rota | Descrição |
| --- | --- |
| `/api/login` | e-mail, senha e ID do aparelho → token + situação do aparelho |
| `/api/aparelho` | situação do aparelho (enquanto aguarda o RH) |
| `/api/me` | dados do colaborador, marcações de hoje, próximo tipo, hora do servidor |
| `/api/ponto` | registra a marcação e devolve o comprovante (4/min) |
| `/api/comprovante/{id}` | comprovante de uma marcação |
| `/api/historico` | espelho do mês (`month=YYYY-MM`) |
| `/api/ajustes` | solicita ajuste (`inclusao`, `desconsideracao`, `alteracao`) |
| `/api/espelho/pdf` | PDF do espelho do mês |
| `/api/biometria/{opcoes,cadastrar,desafio,desativar}` | cadastro e uso da biometria |
| `/api/esqueci-senha` | link de nova senha (sem autenticação) |
| `/api/logout` | revoga o token |

## Documentação

- [docs/ROADMAP.md](docs/ROADMAP.md): pendências, próximos passos e limitações conhecidas.
- [docs/CONFIGURACAO.md](docs/CONFIGURACAO.md): variáveis de ambiente, certificado, produção.
- [CLAUDE.md](CLAUDE.md): visão de arquitetura para desenvolvimento.
