# Ekami Notes 1.0
Caderno digital local, em português, sem dependências externas ou assinatura.

## Testar no Mac
Descompacte o ZIP, abra a pasta no VS Code ou no Finder. Abra `index.html` em um navegador para experimentar (armazenamento de arquivos locais depende do navegador). Para testar a PWA, abra o Terminal na pasta e execute `python3 -m http.server 8000`. Acesse `http://localhost:8000`.

## Instalar no iPad
1. Crie um repositório público no GitHub, por exemplo `ekami-notes`.
2. Envie os arquivos desta pasta para a raiz do repositório (inclusive os ícones e, se possível, `.nojekyll`). Não inclua backups pessoais.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
4. Abra o endereço HTTPS gerado pelo GitHub Pages no Safari do iPad. Compartilhar > Adicionar à Tela de Início > Abrir como App Web > Adicionar.
5. Abra o aplicativo online pelo menos uma vez. Após o cache inicial, ele poderá funcionar offline.

## Escrita
Caneta, marca-texto, borracha, cores, espessura, desfazer/refazer, múltiplos cadernos e páginas. Para usar o dedo, desmarque Só caneta. Quando marcado, eventos de toque são ignorados no papel, reduzindo traços acidentais da palma; não equivale à rejeição nativa do PencilKit. Mouse funciona para teste. Papel pautado, quadriculado, pontilhado, branco e kanji. PDF A4 de todo o caderno com páginas rasterizadas.

## Dados
Os cadernos são salvos em localStorage, no navegador e endereço em uso. Não existe conta ou sincronização. Não limpe dados do site; use Exportar backup regularmente. Importar backup substitui a biblioteca após confirmação. O limite depende da quota do navegador; se o salvamento falhar, aparece aviso e o conteúdo ainda aberto pode ser exportado. Não coloque backups em repositório público. Exportação PDF é para leitura/impressão; para continuar editando, use JSON.

## Limites
Não há conversão de letra manuscrita, importação de PDFs, pressão variável ou sincronização. Não é APK/IPA. A escrita no iPad depende do Safari e da Apple Pencil; teste em hardware real. A instalação offline exige HTTPS ou localhost.
