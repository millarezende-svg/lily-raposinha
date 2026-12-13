# Lily · Mídia Kit

Landing page / mídia kit da **Lily Raposinha**, cachorrinha criadora de conteúdo UGC pet.

Instagram: [@daily.lilyraposinha](https://www.instagram.com/daily.lilyraposinha)

## O que tem na página

- Capa com a foto da Lily e o botão para o Instagram
- Sobre, parceria (como funciona), conteúdo (unboxing, passeios, brincadeiras) e truques
- "Combina com": tipos de marcas e produtos
- "Lily por aí": galeria em movimento
- Contato pelo Instagram

## Estrutura

```
index.html        página completa (HTML, CSS, JavaScript e fotos em um único arquivo)
Lily.html         redireciona o link antigo para a página principal
README.md         este arquivo
```

As 14 fotos ficam dentro do próprio `index.html`, embutidas no código. Por isso o arquivo é grande (cerca de 1 MB).

## Como publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`, e toque em **Save**.
4. Em 1 a 3 minutos a página fica no ar. O endereço aparece no topo da tela de Pages. Endereço: https://millarezende-svg.github.io/lily-raposinha/

## Como editar

- **Textos:** procure o texto desejado dentro do `index.html` e altere.
- **Cores:** ficam no início do `<style>` do `index.html`.
- **Contato:** o botão final e o da capa apontam para o Instagram da Lily.

## Paleta

| Cor | Uso |
|---|---|
| `#B149EA` violeta vibrante | capa, seção de conteúdo, botões |
| `#341878` índigo profundo | faixa de números, seção final, rodapé |
| `#52358E` roxo médio | destaques e molduras |
| `#0A061D` azul-marinho escuro | textos |
| `#F7F1FF` branco-lavanda | fundo das seções claras |

## Tecnologias

HTML, CSS e JavaScript simples, sem frameworks. Fontes do Google Fonts: Playfair Display, Caveat e Figtree. As animações respeitam a configuração de "reduzir movimento" do aparelho.
