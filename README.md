# MLI — Análise Visual de Vínculos

O MLI é um aplicativo web progressivo (PWA) de apoio à análise de vínculos entre pessoas, feito para equipes de segurança pública que trabalham em campo, pelo celular, muitas vezes com sinal fraco ou sem internet.

Este repositório é público e só descreve o projeto. O código-fonte fica num repositório privado, porque o sistema guarda dados pessoais e é de uso restrito. Nada aqui contém dados reais, endereços do sistema, chaves ou configurações de produção.

---

## O problema

Informação sobre pessoas e as relações entre elas costuma ficar espalhada: fotos no celular de cada um, anotações soltas, mensagens trocadas em grupos. Isso dificulta enxergar quem se relaciona com quem, repetir cadastros sem perceber e trabalhar onde não há sinal.

O MLI junta esse trabalho num só lugar, organizado por município, com um grafo visual de vínculos e funcionamento offline.

## O que o sistema faz

- **Cadastro (qualificação) de pessoas:** ficha com dados de identificação, foto principal, fotos complementares, endereço e enquadramentos de um catálogo fixo. A **Qualificação Rápida** fica a um toque em qualquer tela, para registrar alguém em poucos segundos.
- **Grafo de vínculos por município:** canvas interativo em que cada pessoa é um nó e cada relação é uma aresta tipada (familiar, amizade, comercial, profissional, suspeita, outro). O grafo é sincronizado entre aparelhos, com mesclagem por data de alteração e registro de exclusões, para que uma edição não apague a de outra.
- **Busca:** por nome, apelido ou documento em todos os municípios, com listas paginadas em ordem alfabética.
- **Painel inicial:** totais de cadastros, distribuição por município, atividade recente e prévia do mural.
- **Mural de avisos:** recados para a equipe com prazo de validade (24 horas, uma semana ou um mês).
- **Notificações push** quando a equipe registra algo novo.
- **Compartilhamento:** envio da ficha (foto e texto) direto para outros aplicativos pelo recurso nativo de compartilhar do celular.
- **Importação em lote com revisão humana:** transforma exportações de conversas (texto e fotos) em cadastros. Um motor de regras reconhece formatos de legenda, extrai campos, agrupa mensagens, detecta duplicados e, se o operador quiser, lê imagens com OCR local, sem enviar nada para fora do aparelho. Nada é gravado antes da revisão e da confirmação; reimportar o mesmo material não duplica nem sobrescreve.
- **Exportação e importação** num formato próprio e documentado.
- **Administração:** contas criadas só pelo administrador, papéis de acesso (administrador, coordenador e editor), bloqueio e exclusão de contas, e um registro de auditoria das ações sensíveis.

## Funcionamento offline

O aplicativo foi pensado para uso em campo:

- Instalável no celular como PWA, com atualização automática e aviso quando há versão nova.
- Login offline protegido por PIN ou biometria do aparelho.
- Os dados guardados no aparelho ficam cifrados e só abrem depois do desbloqueio.
- Cadastros feitos sem sinal vão para uma fila cifrada e são enviados sozinhos quando a conexão volta; um indicador mostra o que ainda está pendente.

## Arquitetura

```
Interface (React + Tailwind)
        │
Estado de domínio (Zustand)
        │
Camada de adaptação (DataAdapter)
   ├── FirebaseAdapter   → produção
   └── LocalStorageAdapter → desenvolvimento e testes, sem backend
        │
Firebase: Auth · Firestore · Storage · Cloud Functions · App Check · Cloud Messaging
```

- As telas nunca falam direto com o Firebase: tudo passa pela camada de adaptação. Trocar de backend significa escrever uma nova classe de adaptador, não reescrever a interface.
- A navegação é guiada pelo estado da aplicação; a URL é sincronizada com ele, então atualizar a página ou abrir um link leva à tela certa.
- O banco é a fonte da verdade para o grafo; o aparelho só prevalece enquanto o usuário arrasta um nó.
- Operações sensíveis (criar contas, gravar auditoria, controlar tentativas de login) rodam em Cloud Functions, e as regras de acesso ficam no servidor, não só na interface.

## Segurança e privacidade

Em linhas gerais, sem detalhar configurações:

- Sem cadastro público: toda conta nasce pelo administrador, com senha provisória gerada no servidor.
- Controle de acesso por papéis aplicado nas regras do banco e nas funções do servidor.
- Verificação de que as requisições vêm do aplicativo legítimo (App Check).
- Limite de tentativas de login e sessão que expira por inatividade.
- Política de segurança de conteúdo (CSP) restritiva, sem scripts embutidos.
- Registro de auditoria que o próprio cliente não consegue alterar.
- Marca d'água com a identificação do operador nas telas.
- Backups automáticos do banco.
- Uma auditoria de segurança completa e testes de invasão orientaram as correções aplicadas.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Interface | React 18, Vite 6, Tailwind CSS 4, Radix UI, Framer Motion, lucide |
| Estado e formulários | Zustand, React Hook Form, Zod |
| Grafo | @xyflow/react (React Flow) |
| Offline | vite-plugin-pwa (service worker), IndexedDB, Web Crypto, WebAuthn |
| Importação | tesseract.js (OCR local), fflate (arquivos zip) |
| Backend | Firebase (Auth, Firestore, Storage, Cloud Functions em Node 22, App Check, Cloud Messaging) |
| Qualidade | Biome, Husky e commitlint, dependency-cruiser, knip |
| Testes | testes unitários com `node:test`, Playwright, Firebase Emulator Suite |

## Qualidade e testes

- 22 suítes de testes unitários (mesclagem do grafo, permissões, sessão, criptografia do cofre offline, importação e outras).
- 8 suítes de testes de ponta a ponta no navegador com Playwright, incluindo testes contra os emuladores do Firebase com as regras de acesso reais, sem tocar em produção.
- Integração contínua no GitHub Actions: testes, build, checagem de arquitetura (sem dependências circulares), lint e testes de ponta a ponta a cada pull request.
- Commits no padrão Conventional Commits e build obrigatório antes de cada commit.
- Design system próprio com tema escuro e claro, opção de texto maior e contraste AA.

## Como foi desenvolvido

O MLI é desenvolvido por uma pessoa só, com o **Claude Code** como parceiro de engenharia do começo ao fim.

- O repositório tem um `CLAUDE.md` que serve de memória do projeto: estado atual, decisões, regras de negócio, o que evitar e pendências, atualizado a cada entrega.
- Montei um **Time de Desenvolvimento** de agentes do Claude Code: um maestro que planeja e divide o trabalho, e papéis de arquiteto, construtor, QA, designer, segurança e documentação, com revisores e um agente de LGPD sob demanda. Cada tarefa passa por entender, planejar, dividir, executar, conferir e fechar, e nada é dado como pronto sem teste executado.
- Funcionalidades maiores foram construídas com agentes em paralelo e uma etapa de QA independente.
- O projeto evoluiu da versão 1.0 à 2.7.1, com cada versão documentada no histórico.

## Estado

Em uso, na versão 2.7.1. Próximos passos incluem validar o fluxo offline em mais aparelhos e ordenar as listas no servidor para bases maiores.

## Licença

Este repositório de documentação está sob a licença MIT. O código do sistema não é público.
