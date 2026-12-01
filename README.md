# Routes PHP — Micro-Framework MVC & Roteador HTTP

Sistema próprio de roteamento HTTP e estrutura MVC desenvolvido do zero em **PHP 8+ orientado a objetos**, sem uso de frameworks externos de mercado. O projeto implementa um roteador dinâmico com expressões regulares, um **Container de Injeção de Dependências (Autowiring)** baseado na Reflection API do PHP, abstração de Request/Response e camada de conexão com banco de dados MySQL via PDO.

---

## Funcionalidades

- **Roteador HTTP com Regex (`Src\Core\Routes`)**:
  - Registro de rotas para os métodos `GET` e `POST` (`$rota->get()` e `$rota->post()`).
  - Suporte a parâmetros dinâmicos nomeados na URL (ex.: `/home/{id}`), convertidos automaticamente para grupos nomeados em Regex.
  - Tratamento de rotas inexistentes com retorno HTTP `404` e captura de falhas internas com HTTP `500`.
- **Container de Injeção de Dependências (`Src\Core\Container`)**:
  - Resolução recursiva e automática (Autowiring) das dependências tipadas no `__construct` dos Controllers utilizando `ReflectionClass` e `ReflectionNamedType`.
- **Abstração de Requisição e Resposta**:
  - `Src\Core\Request`: leitura estruturada de parâmetros dinâmicos da rota (`$request->param()`) e dados submetidos via formulário `$_POST` (`$request->post()`).
  - `Src\Core\Response`: utilitário para redirecionamentos HTTP (`$response->redirect()`).
- **Estrutura Base MVC**:
  - `Controller`: classe abstrata com renderização de views (`src/view/*.php`) e injeção de variáveis via `extract()`.
  - `Database` & `Model`: conexão MySQL via `PDO` configurada com `utf8mb4`, `ERRMODE_EXCEPTION`, `FETCH_ASSOC` e `EMULATE_PREPARES = false`, consumida pelas models da aplicação (como `Usuario`).
- **Variáveis de Ambiente e Autoload PSR-4**:
  - Credenciais isoladas em arquivo `.env` carregadas com `vlucas/phpdotenv`.
  - Carregamento automático de classes mapeado sob o namespace `Src\` pelo Composer e ponto de entrada isolado em `public/index.php`.

---

## Tecnologias Utilizadas

- **PHP 8+** (`declare(strict_types=1)`, Reflection API, PDO)
- **Composer** (Autoload PSR-4 e scripts)
- **vlucas/phpdotenv** (`^5.7`) — Gerenciamento de variáveis de ambiente
- **symfony/var-dumper** (`^8.1`, dev) — Inspeção e debug durante o desenvolvimento
- **MySQL / MariaDB**

---

## Estrutura de Arquivos

```text
routes-php/
├── public/
│   └── index.php                 # Front Controller (ponto de entrada único)
├── src/
│   ├── controller/
│   │   ├── Controller.php        # Controller base abstrato (renderização de views)
│   │   └── HomeController.php    # Controller de exemplo com injeção de dependência
│   ├── core/
│   │   ├── Container.php         # Container de Injeção de Dependências via Reflection
│   │   ├── Database.php          # Conexão PDO MySQL configurada via $_ENV
│   │   ├── Response.php          # Helper de resposta e redirecionamento HTTP
│   │   ├── request.php           # Encapsulamento de parâmetros de URL e POST
│   │   └── routes.php            # Motor de registro e despacho de rotas HTTP
│   ├── model/
│   │   ├── Model.php             # Model abstrata integrada à camada Database
│   │   └── Usuario.php           # Model representando a tabela 'usuarios'
│   ├── routes/
│   │   └── rotas.php             # Declaração das rotas da aplicação
│   └── view/
│       └── home.php              # View de exemplo renderizada pelo HomeController
├── MELHORIAS.md                  # Roadmap técnico de evolução da arquitetura
└── composer.json
```

---

## Exemplo de Definição de Rotas

No arquivo `src/routes/rotas.php`:

```php
<?php

$rota->get('/home/{id}', 'HomeController', 'home');
$rota->get('/teste', 'HomeController', 'teste');
```

E no controller (`src/controller/HomeController.php`), as dependências do construtor são injetadas automaticamente pelo `Container`, enquanto `Request` e `Response` são passados na execução da action:

```php
class HomeController extends Controller
{
    public function __construct(private Usuario $usuario) {}

    public function home(Request $request)
    {
        // Captura o parâmetro {id} da URL: $request->param('id')
        parent::view('home');
    }

    public function teste(Request $request, Response $response)
    {
        $response->redirect('/home/11');
    }
}
```

---

## Como Executar Localmente

### Pré-requisitos
- **PHP 8.0+** instalado
- **Composer** instalado
- **MySQL** (opcional caso deseje testar consultas via `Database::conn()`)

### Passo a passo

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/felipecarvalho-back/routes-php.git
   cd routes-php
   ```

2. Instale as dependências do Composer:
   ```bash
   composer install
   ```

3. Crie um arquivo `.env` na raiz do projeto com as variáveis de conexão esperadas pelo `Dotenv` e pela classe `Database`:
   ```env
   DB_SERVIDOR=localhost
   DB_PORT=3306
   DB_NAME=routes_php
   DB_USER=root
   DB_PASS=
   ```

4. Inicie o servidor embutido do PHP utilizando o script configurado no `composer.json`:
   ```bash
   composer start
   ```
   *(Ou diretamente com `php -S localhost:8000 public/index.php`)*

5. Acesse no navegador:
   - `http://localhost:8000/home/1` — Renderiza a view `home.php`
   - `http://localhost:8000/teste` — Testa o redirecionamento para `/home/11`

---

Desenvolvido por **Felipe Oropeza** ([@felipecarvalho-back](https://github.com/felipecarvalho-back))
