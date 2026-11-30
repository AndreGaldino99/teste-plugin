# Teste Plugin

Protótipo de instalação do Claude Code Desktop pelo navegador. A skill `/teste-plugin:ola` responde `Olá! O plugin está funcionando.`

- `.claude-plugin/marketplace.json` é o catálogo publicado na raiz do repositório.
- `plugins/teste-plugin/.claude-plugin/plugin.json` identifica o plugin.
- `plugins/teste-plugin/skills/ola/SKILL.md` define a skill.
- `preview.html` prepara o botão de teste para a URL GitHub do catálogo.

## Testar no Chrome

1. Abra `preview.html` no Chrome.
2. Confira a URL do marketplace e clique em **Preparar link**. Se estiver testando um fork, informe a URL HTTPS dele.
3. Em uma conta sem esse marketplace, clique em **Usar no Claude** e aceite **Abrir Claude**. Confirme que a tela de instalação mostra o repositório e o plugin `teste-plugin`.
4. Confirme a instalação no app. Abra uma sessão local na aba **Code**, execute `/teste-plugin:ola` e confira a resposta.

A rota `claude://claude.ai/customize/plugins/new` depende da versão do Claude Desktop e não faz parte dos links públicos documentados. Integre o botão ao site público depois de validar o fluxo completo. Abrir uma sessão vazia não atende ao teste.

## HTML para o site

Para apontar para um fork, altere o valor de `marketplace`. O botão de teste já faz a codificação da URL.

```html
<a href="claude://claude.ai/customize/plugins/new?marketplace=https%3A%2F%2Fgithub.com%2FAndreGaldino99%2Fteste-plugin&amp;plugin=teste-plugin">
  Usar no Claude
</a>
```
