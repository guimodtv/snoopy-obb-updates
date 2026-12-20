# SNOOPY OBB — distribuição pública de atualização

Este repositório é **público**. O app iOS consulta [`config.json`](config.json) ao abrir o painel e guarda a última configuração válida no aparelho para uso offline.

## Alterar apenas os quatro estados (sem gerar IPA)

1. Abra `config.json` no GitHub e toque em **Edit**.
2. Altere `false` para `true` (ligado) ou `true` para `false` (desligado) em `function1` a `function4`.
3. Salve com **Commit changes** na branch `main`.
4. Na próxima abertura do painel com internet, o app baixa e aplica a configuração; sem internet, usa a última versão salva.

Para uma mudança só nos estados, mantenha `version` e `build_number` como estão. Se aumentar o `build_number`, o app entenderá que existe uma IPA mais nova e tentará baixá-la.

## Publicar uma nova versão do app

Alterações de código Swift ou de lógica nativa exigem uma nova IPA; o iOS não permite que o app substitua seu próprio código por um ZIP recebido da internet. Para uma versão nova:

1. Gere uma nova IPA e incremente o número de build do app.
2. Crie uma Release no GitHub e anexe a IPA com o nome estável `SNOOPY-OBB-latest.ipa` e o pacote atualizado com o nome `SNOOPY-OBB-transferencia-latest.zip`.
3. Atualize `version` e `build_number` em `config.json` e faça commit em `main`.
4. O app detecta o build maior, baixa a IPA para os arquivos do app e oferece o compartilhamento. A instalação continua manual, pelo mesmo método de sideload/assinatura usado para instalar o app.

O link do ZIP é um pacote de fonte/transferência para download humano; o app **não executa nem aplica** esse código. As quatro funções continuam visuais e sem ações próprias; o JSON controla apenas o estado exibido.

## Formato atual

- `schema_version`: versão do formato do JSON (não é a versão do app).
- `version`: versão visível do app.
- `build_number`: comparado com `CFBundleVersion` instalado.
- `functions.function1` a `function4`: `true` ou `false`.
- `zip_url`: link da última transferência de fonte.
- `ipa_url`: link da última IPA.

A Release inicial corresponde ao app `1.1.2`, build `11`. A IPA foi gerada sem assinatura; para instalá-la, é necessário o método de assinatura/sideload compatível com a instalação original. Como todo conteúdo deste repositório é público, não coloque chaves, certificados nem credenciais aqui.
