# Sistema de Gestão de Encomendas

Aplicação Java 21 com Spring Boot, Spring Security, JPA e Flyway. Inclui uma interface HTML/CSS/JavaScript servida pela própria aplicação.

## Integrantes

- Anderson Melo de Andrade
- Eduardo Cabral
- Gustavo Chagas do Nascimento
- Paulo Cezar de Medeiros
- Pedro Jorge Romero

## Funcionalidades

- Cadastro de clientes com celular e senha protegida por BCrypt.
- Acesso por perfil: administrador, atendente, produção, cliente e entrega.
- Pedidos com itens, quantidades, valores calculados e histórico.
- Fluxo único por pedido: em análise, aprovado, fila, em produção e finalizado.
- Edição permitida até fila, com bloqueio ao iniciar produção e proteção contra alterações concorrentes.
- Cliente consulta somente seus pedidos; a interface atualiza as listas a cada 10 segundos.
- Telas para clientes, equipe, atendimento e produção. Operações de entrega e dashboard administrativo completo ainda estão pendentes.

## Executar pelo IntelliJ

1. Abra o projeto e selecione JDK 21.
2. Recarregue o projeto Maven.
3. Na configuração de execução, selecione `br.edu.uniesp.sistemadegestao.SistemaDeGestaoApplication`.
4. Defina `APP_ADMIN_CELULAR` (DDD e número, somente dígitos) e `APP_ADMIN_SENHA` (mínimo de 8 caracteres, máximo de 72 bytes UTF-8).
5. Execute e acesse http://localhost:8080.

O administrador inicial é criado somente quando a tabela de usuários está vazia. Não há senha padrão. O perfil local usa H2 em memória: os dados desaparecem ao encerrar a aplicação.

Pelo terminal, com Java 21 e as variáveis configuradas:

```powershell
.\mvnw.cmd spring-boot:run
```

## Testes

1. Rodar os testes automatizados (backend)

No terminal (PowerShell), na raiz do projeto, execute:

powershell
.\mvnw.cmd clean test

2. Testar o fluxo completo no navegador (demo ao vivo)

O perfil padrão (local, definido em application.yaml) usa H2 em memória, então não precisa subir PostgreSQL nem Docker — basta ter o JDK 21 instalado. (Os dados somem ao encerrar a aplicação.)

Passo 1: Definir o administrador inicial e subir a aplicação

No PowerShell:

powershell
$env:APP_ADMIN_CELULAR="83999990000"
$env:APP_ADMIN_SENHA="admin1234"
.\mvnw.cmd spring-boot:run

Passo 2: Criar os usuários de teste (como Administrador)

Entre com o celular e senha do Admin (83999990000 / admin1234).
Na aba Equipe → Cadastrar usuário, crie:
Um usuário com perfil Atendente (ex.: celular 83999990001, senha 12345678).
Um usuário com perfil Produção (ex.: celular 83999990002, senha 12345678).
Na aba Clientes → Novo cliente, cadastre um Cliente (ex.: Maria, celular 83999990003, senha 12345678).

Passo 3: Testar o fluxo completo + polling de 10 segundos

Para ver a atualização automática em ação, abra duas janelas (por exemplo, uma janela normal e uma aba anônima, ou dois navegadores):

Janela 1 — Atendente:
Entre com o celular/senha do Atendente.
Vá em Pedidos → Novo pedido, selecione o cliente cadastrado, adicione um ou mais produtos e clique em Lançar pedido (ele nasce em Em análise).
Janela 2 — Cliente:
Entre na aba anônima com o celular/senha do Cliente (83999990003).
Confira em Meus pedidos que aparece apenas o pedido desse cliente, com status Em análise.
Deixe essa janela aberta na lista (sem abrir o modal de detalhes, pois o polling pausa enquanto um modal está aberto).
Janela 1 — Produção:
Saia da conta do Atendente e entre com o usuário de Produção (83999990002).
Clique em Ver pedido e use o botão Avançar para ... para percorrer as etapas:
Em análise → Aprovado → Na fila → Em produção → Finalizado.
Conferir o polling na Janela 2 (Cliente):
Sem recarregar a página, aguarde até 10 segundos na janela do Cliente: o status do card e o horário na barra (Atualização a cada 10 s · HH:MM:SS) serão atualizados automaticamente.
Você também pode clicar em Ver pedido como Cliente para conferir a linha do tempo com data e responsável de cada etapa.



```powershell
.\mvnw.cmd clean test
```

A última validação passou nos 24 testes, incluindo concorrência e isolamento entre clientes. O JavaScript foi validado sintaticamente; a validação visual automatizada ficou incompleta por indisponibilidade do acesso ao navegador.

## Organização

Os módulos em `br.edu.uniesp.sistemadegestao.internal` seguem as camadas `controller`, `dto`, `entity`, `mapper`, `repository` e `service`.

Consulte [IMPLEMENTACAO.md](IMPLEMENTACAO.md) para detalhes das APIs e [ESCOPO-ENCOMENDAS.md](ESCOPO-ENCOMENDAS.md) para o escopo funcional.

O projeto foi desenvolvido a partir da estrutura de [assistencia-uniesp](https://github.com/JonasBernardino/assistencia-uniesp), preservando o histórico e os módulos legados.
