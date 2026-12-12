# Criterium

Site institucional estático em português de Portugal. Abra `index.html` num navegador para o consultar localmente.

## Edição

Edite os serviços e as entregas em `index.html`, na secção com o identificador `servicos`. Os serviços complementares encontram-se imediatamente a seguir. A identificação profissional e os contactos ficam no rodapé, com o identificador `contactos`. Guarde o ficheiro em UTF-8. Os estilos estão em `estilo.css` e as assinaturas vetoriais e fontes em `assets/`.

## Publicação

O GitHub Pages publica a raiz da ramificação `main`. Para atualizar o site depois de rever as alterações, abra o terminal nesta pasta e execute:

```powershell
git add -- index.html estilo.css assets README.md
git commit -m "Atualizar site da Criterium"
git push origin main
```

Consulte a execução de Pages no separador Actions do repositório. Se precisar de iniciar sessão na CLI do GitHub, execute `gh auth login --web --git-protocol https`.

A fonte Montserrat é distribuída com a licença em `assets/OFL.txt`.
