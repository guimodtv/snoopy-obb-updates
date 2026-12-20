# SNOOPY OBB — distribuição pública de atualização

Este repositório é **público**. O app iOS consulta [`config.json`](config.json) ao abrir o painel e guarda a última configuração válida no aparelho para uso offline.

## Alterar os estados das funções (sem gerar IPA)

1. Abra `config.json` no GitHub e toque em **Edit**.
2. Altere `false` para `true` (ligado) ou `true` para `false` (desligado) em `functions.function1` a `function4`.
3. Salve com **Commit changes** na branch `main`.
4. Na próxima abertura do painel com internet, o app baixa a configuração; sem internet, usa a última versão salva.

Na configuração publicada atual, `function1` está ligada para liberar o botão do `.3105`; `function2`, `function3` e `function4` continuam desligadas. O botão baixa e importa o pacote para a biblioteca do app; ele **não aplica o patch automaticamente**. Sem uma nova IPA, mudanças no JSON não adicionam recursos nativos.

Para uma mudança só nos estados, mantenha `version` e `build_number` como estão. Se aumentar `build_number`, o app entenderá que existe uma IPA mais nova e tentará baixá-la.

## Publicar uma nova versão do app

## Publicar uma nova versão do app

Alterações de código Swift ou de lógica nativa exigem uma nova IPA; o iOS não permite que o app substitua seu próprio código por um ZIP recebido da internet. Para uma versão nova:

1. Gere uma nova IPA e incremente o número de build do app.
2. Crie uma Release no GitHub e anexe a IPA com o nome estável `SNOOPY-OBB-latest.ipa`, a transferência atualizada como `SNOOPY-OBB-transferencia-latest.zip` e o arquivo `HSPEITOSNOOPYOBB.3105`.
3. Atualize `version` e `build_number` em `config.json` e faça commit em `main`.
4. O app detecta o build maior, baixa a IPA para os arquivos do app e oferece o compartilhamento. A instalação continua manual, pelo mesmo método de sideload/assinatura usado para instalar o app.

Depois que essa IPA estiver instalada, substituir o asset `HSPEITOSNOOPYOBB.3105` por outro pacote com o mesmo nome e manter `function_package_urls.function1` permite atualizar o pacote sem gerar outra IPA. A importação é manual pelo botão; o conteúdo continua sem aplicação automática.

O ZIP é um pacote de fonte/transferência para download humano; o app **não executa nem aplica** o código Swift dele.

## Formato atual do JSON

- `schema_version`: versão do formato do JSON (não é a versão do app).
- `version`: versão visível do app.
- `build_number`: comparado com `CFBundleVersion` instalado.
- `functions.function1` a `function4`: `true` ou `false`.
- `function_package_urls.function1`: URL pública do pacote `.3105` da Função 1.
- `zip_url`: link da última transferência de fonte.
- `ipa_url`: link da última IPA.

A Release correspondente a este config deve identificar a IPA como app `1.1.3`, build `12`. A IPA é unsigned; para instalá-la, é necessário o método de assinatura/sideload compatível com a instalação original. Como todo conteúdo deste repositório é público, não coloque chaves, certificados nem credenciais aqui.
