# Portfólio de Igor Mazeti

Portfólio pessoal em Next.js com foco em análise e visualização de dados. Inclui os estudos de caso DataVision e Gym OS, temas claro e escuro e navegação responsiva.

## Desenvolvimento local

```bash
npm install
npm run dev
```

Abra `http://localhost:3000`.

## Verificações

```bash
npm run lint
npm run typecheck
npm run build
```

## Publicação

O projeto gera uma exportação estática em `out/` com `npm run build`. O workflow em `.github/workflows/pages.yml` publica essa pasta no GitHub Pages quando há um push para `main`. Configure **Settings → Pages → Source: GitHub Actions** no repositório `IgorMzt.github.io`.

O workflow define `NEXT_PUBLIC_SITE_URL=https://igormzt.github.io` para os metadados sociais e o sitemap. Se usar um domínio próprio, altere essa variável no workflow e configure o domínio em **Settings → Pages** antes de publicar novamente.

## Atualizar conteúdo

- Página inicial, formação, cursos e contato: `src/app/page.tsx`. Novos cursos entram na lista `courses` no início do arquivo.
- Projetos em destaque: `src/components/project-card.tsx`.
- Estudos de caso: `src/components/datavision-case-study.tsx` e `src/components/gym-os-case-study.tsx`.
- Imagens do DataVision: `public/images/datavision/`.
- Currículos em PDF: `public/curriculos/`. Mantenha os nomes dos arquivos ao atualizar as versões para preservar os links da página de contato.

## Cópia acadêmica isolada
A origem foi clonada apenas para leitura, removida da configuração local e a tag v1 preserva o commit original 7d98c5e. A v2 contém a revisão e documentação, acessível pelo rodapé "Atividade acadêmica". O workflow de publicação original foi removido apenas da cópia para evitar deploy automático. O repositório oficial não foi modificado.

### Verificação
- Instalação oficial Impeccable concluída, conforme evidence/install.log.
- Detector CLI executado no código da v1 e v2: ambos retornaram zero achados; isso não prova ausência de problemas.
- Lint, TypeScript e segunda compilação concluídos. Next.js emitiu alerta de vulnerabilidade na versão existente; atualizar antes de produção.
- 20 verificações renderizadas em 375 e 1280 px, sem overflow ou erros JavaScript (evidence/browser.json); capturas comparativas disponíveis.
- As intervenções estão vinculadas aos comandos, mas não constituem prova de execução individual no chat da skill. O modo Live ainda não foi comprovado.

### Executar
npm ci
npm run dev
Abra http://localhost:3000 e acesse a atividade pelo rodapé. Para exportar HTML: npm run build (out/).

### Publicar exclusivamente em outro repositório
Crie um repositório vazio chamado portfolio-impeccable. Na pasta extraída, execute:
```sh
git remote add origin https://github.com/IgorMzt/portfolio-impeccable.git
git push -u origin main
git push origin --tags
```
Não use o endereço do portfólio oficial. A publicação depende da sua autenticação no GitHub.
