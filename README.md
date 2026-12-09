# Infomind Company – Landing page institucional

Landing page da Infomind Company, agência digital fictícia especializada em landing pages comerciais. Projeto acadêmico da QI – Faculdade e Escola Técnica, desenvolvido conforme a Etapa 2 (Engenharia de Requisitos e Prototipagem).

**Integrantes:** Ana Luísa Duarte, Camila Coelho e Stéfany Viel Mello.

## Tecnologias

HTML5, CSS3 e JavaScript puro, sem frameworks (RNF13).

## Estrutura de pastas

```
infomind-landing/
├── index.html          → estrutura, estilos (<style>) e comportamentos (<script>) em um único arquivo
├── assets/img/         → logotipos, favicon e imagem de compartilhamento
└── README.md
```

## Como abrir

Basta abrir o arquivo `index.html` no navegador. Para testar como no servidor, use a extensão **Live Server** do Visual Studio Code.

## Modo demonstração do formulário

Enquanto o endereço do serviço de recebimento não for configurado, o formulário funciona em **modo demonstração**: o envio é simulado e a confirmação aparece normalmente. Os dados que seriam enviados aparecem no console do navegador (F12).

Para demonstrar o aviso de falha no envio (RF14), abra a página com `?simular=falha` no final do endereço, por exemplo: `index.html?simular=falha`.

## Como ativar o envio real (RF11)

1. Crie uma conta gratuita em [formspree.io](https://formspree.io) e um novo formulário, informando o e-mail da agência.
2. Copie o endereço gerado (algo como `https://formspree.io/f/abcdwxyz`).
3. No início do arquivo o `<script>` no final do `index.html`, cole o endereço em `formEndpoint`.

No mesmo bloco `CONFIG` é possível alterar o número do WhatsApp, a mensagem inicial e o e-mail de contato.

## Publicação (RNF10)

1. Envie o projeto para um repositório no GitHub.
2. Em **Settings → Pages**, selecione a branch `main` e a pasta raiz.
3. Em poucos minutos a página estará disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`, já com HTTPS.

## Onde cada requisito está implementado

| Requisito | Onde |
|---|---|
| RF01 Cabeçalho | `index.html` (header) e o `<style>` do `index.html` seção 4 |
| RF02 Seção ativa | o `<script>` do `index.html` → `configurarMenuAtivo` |
| RF03 Menu para celulares | o `<script>` do `index.html` → `configurarMenuMobile` |
| RF04 a RF07 Seções de conteúdo | `index.html` |
| RF08 a RF15 Formulário | o `<script>` do `index.html` → `configurarFormulario` |
| RF16 e RF17 WhatsApp e e-mail | o `<script>` do `index.html` → `configurarLinksDeContato` |
| RF18 Rodapé | `index.html` (footer) |
| RF19 Política de privacidade | o `<script>` do `index.html` → `configurarPoliticaPrivacidade` |
| RF20 Voltar ao topo | o `<script>` do `index.html` → `configurarVoltarAoTopo` |
| RF21 Conversões | o `<script>` do `index.html` → `registrarEvento` (ativo quando o Google Analytics for instalado) |

## Observação

O e-mail, o telefone e o perfil de Instagram utilizados são fictícios e devem ser substituídos pelos dados reais antes da publicação.
