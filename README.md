# Desafio de Nivelamento PHP: CLI Service Monitor

## Objetivo

Criar uma prova de conceito arquitetural em PHP puro (8.0+) para demonstrar domínio prático em Orientação a Objetos, Injeção de Dependência, PSR-4 e Tipagem Estrita antes de ingressar no framework Laravel.
A aplicação será um utilitário de linha de comando (CLI) para verificar o status de serviços na rede (ex: nós de um homelab, containers ou APIs externas).

---

## Roadmap de Estudos

Antes de codificar o desafio, foque **exclusivamente** nestes 5 pilares do PHP moderno:

1. **Setup Direto e Reto:**
   - Instalação via gerenciador de pacotes do SO (evite XAMPP/WAMP).
   - Uso do servidor embutido (`php -S localhost:8000`) ou execução direta no terminal (`php index.php`).
2. **Sintaxe e Tipagem Estrita (PHP 8+):**
   - Declaração `declare(strict_types=1);`.
   - _Type Hinting_ e _Return Types_ explícitos.
   - Manipulação de arrays associativos e _Arrow Functions_ (`fn() => ...`).
3. **Orientação a Objetos (OOP) Adaptada:**
   - **Injeção de Dependência:** Passagem de instâncias via construtor.
   - **Traits:** Criação e uso (como o Laravel injeta comportamentos).
   - **Métodos Mágicos:** Foco em `__construct` e `__get`.
4. **Ecossistema e Arquitetura:**
   - **Composer:** Inicialização (`composer init`) e gerenciamento de pacotes.
   - **Namespaces e Autoloading (PSR-4):** Como mapear classes para o sistema de arquivos sem usar `require`.
5. **Tratamento de Exceções:**
   - Blocos `try/catch`.
   - Criação de exceções customizadas estendendo a classe nativa `Exception`.

---

## Especificação do Desafio

### Stack Técnica

- PHP 8.0+
- Composer (Apenas para Autoloading, sem pacotes de terceiros)
- Execução exclusiva via Terminal (CLI)

### Requisitos Arquiteturais

#### 1. Estrutura e Autoloading

- A aplicação deve ser inicializada via Composer (`composer init`).
- O autoloader deve seguir o padrão **PSR-4**, mapeando o namespace base `App\` para o diretório `src/`.
- É **proibido** o uso de `require` ou `include` no código, exceto pela chamada do `vendor/autoload.php` no arquivo de entrada (`index.php`).

#### 2. Padrões de Código (Clean Code)

- **Strict Types:** Absolutamente todo arquivo `.php` (classes, interfaces, traits) deve declarar `declare(strict_types=1);` na primeira linha.
- **Assinaturas Tipadas:** Todos os métodos e funções devem conter tipagem explícita para os parâmetros recebidos e para o retorno.

#### 3. Orientação a Objetos

- **Contratos (Interfaces):** Criar uma interface `CheckerInterface` com a assinatura do método `check(string $target): bool`.
- **Polimorfismo:** Implementar no mínimo duas classes que assinem o contrato `CheckerInterface`:
  - `HttpChecker`: Simula ou executa a checagem de uma URL.
  - `PingChecker`: Simula ou executa a checagem de um IP.
- **Injeção de Dependência:** Criar uma classe `ServiceMonitor`. O construtor desta classe não deve instanciar dependências diretamente usando `new`. Em vez disso, deve exigir uma instância de `CheckerInterface` via injeção.
- **Traits:** Criar um trait `Loggable` responsável por formatar e imprimir o status da checagem no terminal. A classe `ServiceMonitor` deve utilizar este trait.

#### 4. Tratamento de Exceções

- Criar uma classe de exceção customizada chamada `ServiceOfflineException` (estendendo a `Exception` nativa do PHP).
- Se a checagem do serviço falhar, o método responsável deve lançar esta exceção.
- O arquivo de entrada (`index.php`) deve implementar um bloco `try/catch` para capturar essa exceção e exibir uma mensagem amigável no terminal, sem expor a _stack trace_ do PHP.

### Estrutura Sugerida de Diretórios

```text
/
├── src/
│   ├── Checkers/
│   │   ├── CheckerInterface.php
│   │   ├── HttpChecker.php
│   │   └── PingChecker.php
│   ├── Exceptions/
│   │   └── ServiceOfflineException.php
│   ├── Traits/
│   │   └── Loggable.php
│   └── ServiceMonitor.php
├── composer.json
└── index.php
```

### Critérios de Aceite (Quality Gates)

1. Rodar `php index.php` no terminal não retorna erros de sintaxe ou de _Class Not Found_.
2. Nenhuma classe é instanciada dentro da outra, respeitando a Injeção de Dependência e o uso do Contrato (Interface).
3. Alterar a verificação de um serviço Web (`HttpChecker`) para um serviço de rede local (`PingChecker`) no `index.php` não exige **nenhuma** modificação interna na classe `ServiceMonitor`.
