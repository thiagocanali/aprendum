# Aprendum

**Aprenda no seu ritmo. Conquiste o seu futuro.**

Aprendum é um espaço pessoal de aprendizagem e produtividade, feito para ajudar a transformar objetivos em prática consistente.

## Funcionalidades

- **Planejamento:** tarefas com categoria, prioridade, prazo, filtros e busca. O Plano de estudos gera tarefas automaticamente a partir de um objetivo, frequência semanal e duração.
- **Visão diária:** progresso, tarefas atrasadas e três prioridades sugeridas.
- **Evolução semanal:** minutos de foco, sessões concluídas, cartões revisados, atividade por dia e sequência de dias ativos.
- **Plano de estudos:** metas com sessões semanais, duração por sessão, cronograma automático e progresso por tarefas concluídas.
- **Aprendum Academy:** trilhas guiadas de lógica de programação, fundamentos da Web e Git, com módulos, exercícios práticos e progresso salvo localmente.
- **Jornada Full Stack:** quatro projetos progressivos — site responsivo, CRUD JavaScript, API REST e produto integrado — com checklist persistente, guias passo a passo, exemplos de código, testes, critérios verificáveis e laboratórios interativos para praticar sem sair do navegador.
- **Flashcards:** baralhos próprios, navegação e edição de cartões.
- **Revisão inteligente:** repetição espaçada com avaliações *Errei*, *Difícil*, *Lembrei* e *Fácil*.
- **Foco:** temporizador Pomodoro de 25 minutos, com modo de demonstração.
- **Dados portáteis:** exportação CSV de tarefas e backup/restauração JSON de toda a aplicação.
- **Personalização:** tema claro/escuro e preferências salvas.
- **PWA:** instalável e com shell offline para uso sem conexão após o primeiro carregamento.

## Executar localmente

Não há build ou dependências. Basta servir a pasta por HTTP:

```bash
python -m http.server 8080
```

Abra http://localhost:8080.

> O Service Worker e a instalação PWA exigem localhost ou HTTPS.

## Dados e privacidade

A versão atual é local-first: tarefas, planos de estudo, flashcards, preferências, progresso dos módulos da Academy e das etapas da Jornada Full Stack, respostas temporárias dos laboratórios (não persistidas), estatísticas do dia e histórico de atividade (até 365 dias) ficam no armazenamento do navegador (`localStorage`). Os planos geram tarefas datadas que podem ser concluídas ou reorganizadas na aba Tarefas. O histórico registra sessões de foco concluídas, revisões de cartões e tarefas concluídas. Não há conta, API, sincronização entre dispositivos ou banco de dados nesta versão. Use **Baixar backup** regularmente para manter uma cópia dos seus dados.

A chave de armazenamento legada `studysaver:v1` foi preservada para que os dados existentes continuem disponíveis após a atualização.

## Publicação

O projeto é estático e pode ser publicado diretamente na Vercel, sem etapa de build. O arquivo `sw.js` deve ser servido na raiz do domínio para controlar a aplicação.
