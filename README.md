# NestJS Task Manager

Projeto de estudo de back-end com NestJS e TypeScript, voltado à organização de módulos, controllers, serviços e endpoints HTTP.

## Tecnologias

- NestJS
- TypeScript
- Node.js
- Vitest

## Funcionalidades atuais

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/tasks/get` | Retorna uma lista de tarefas de exemplo. |
| GET | `/tasks/:id` | Demonstra a leitura de um parâmetro de rota; retorna uma mensagem com o ID. |

Os dados ainda são simulados. Não há persistência em banco nem CRUD completo nesta versão.

## Executar localmente

```bash
git clone https://github.com/GabiGiovanna/nestjs-task-manager.git
cd nestjs-task-manager
npm ci
npm run start:dev
```

Servidor configurado para utilizar a porta definida em `PORT` ou, por padrão, a porta 3000.

## Comandos de desenvolvimento

- `npm run build`: gera o build.
- `npm run test`: executa os testes unitários configurados.
- `npm run test:e2e`: executa os testes de integração HTTP configurados.

## Referência

Estrutura inicial baseada no template do [NestJS](https://github.com/nestjs/nest).
