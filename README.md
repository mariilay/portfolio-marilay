# Portfólio Marilay — GitHub Pages

Site estático no mesmo modelo visual do portfólio atual (modelo Maria Lima),
com os **43 vídeos aprovados** (16 fotos, 45 marcas com logo, montador de
pacotes) seção de feedbacks de marcas e espaços ilimitados para vídeos futuros em todas as categorias:
Maquiagem, Cabelo, Skincare, Moda, Fragrâncias, TikTok Shop, Unboxing e
Viagens.

## Publicar (uma vez só)

1. Criar conta no GitHub (se ainda não tiver) e um repositório **público**
   (ex.: `portfolio-marilay`).
2. Enviar todo o conteúdo desta pasta para a branch `main` do repositório
   (pelo site: **Add file → Upload files**, ou pedindo para a Muse enviar
   depois de conectar o GitHub).
3. No repositório: **Settings → Pages → Build and deployment → Deploy from a
   branch → `main` / `/ (root)` → Save**.
4. O link fica `https://SEU-USUARIO.github.io/portfolio-marilay/` e **não
   muda nunca** — toda atualização entra nesse mesmo endereço.

## Adicionar vídeos novos (atualizar)

Abrir `editor.html` no mesmo link
(`https://SEU-USUARIO.github.io/portfolio-marilay/editor.html`), preencher
usuário, repositório e a chave de acesso (token fine-grained só deste
repositório, permissão **Contents: Read and write**), escolher categoria,
título e vídeo MP4 (de preferência até 25 MB, para abrir rápido) e tocar em
**Publicar**. O vídeo e a capa são enviados ao repositório e registrados em
`extra-videos.json`; em alguns minutos aparecem no portfólio, no mesmo link.

Sem o editor, também dá para atualizar manualmente: subir o MP4 em
`assets/videos/novos/`, a capa em `assets/photos/novos/` e acrescentar a
entrada correspondente em `extra-videos.json`.

## Adicionar feedbacks de marcas

A seção **“O que as marcas dizem”** começa com três espaços editáveis
claramente marcados, sem depoimentos inventados. No mesmo `editor.html`,
na parte **“Adicionar feedback de marca”**, preencher nome da marca,
equipe/cargo (opcional) e colar o feedback real recebido; ao publicar, ele
é registrado em `feedbacks.json` e aparece no portfólio, no mesmo link.
Também dá para editar `feedbacks.json` manualmente, acrescentando objetos
com `brand`, `role` e `text`.

## Observações

- Vídeos atuais são as cópias otimizadas para web (abrem rápido no play);
  os originais seguem no editor salvo da Mari.
- Repositório público: tudo aqui fica visível para qualquer pessoa com o
  link, como um portfólio para marcas deve ser. Nunca colocar senhas,
  documentos ou dados pessoais nesta pasta.
- Limites do GitHub: arquivo até 100 MB; site do Pages até ~1 GB
  (hoje ~203 MB, sobra espaço para muitos vídeos otimizados).
