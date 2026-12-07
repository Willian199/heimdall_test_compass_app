# Origem do Compass

- Repositório original: https://github.com/flutter/samples
- Pasta extraída: `compass_app/`
- Commit da extração inicial: `6e54d9000b5d39be3e29c4938a248da570579347`
- Código nesse commit: https://github.com/flutter/samples/tree/6e54d9000b5d39be3e29c4938a248da570579347/compass_app
- Documentação de arquitetura: https://docs.flutter.dev/app-architecture/case-study
- Data da extração: 2026-12-07 (America/Sao_Paulo)

## Histórico

O histórico foi extraído com `git subtree split --prefix=compass_app`, preservando autores, mensagens e datas dos commits que afetam essa pasta. Os identificadores dos commits mudam porque as árvores e a ancestralidade mudam com a extração.

O commit de adaptação posterior à extração contém somente a preparação do repositório independente. Nenhum outro aplicativo de exemplo foi incluído.

## Adaptações

- `compass_app/` passou a ser a raiz do repositório, preservando `app/`, `server/` e `docs/`.
- Um workspace Dart local passou a agrupar apenas `app` e `server`.
- A dependência por caminho `../../analysis_defaults` foi removida dos dois pacotes; a configuração compartilhada original de análise foi copiada para `analysis_options.yaml` na raiz, com `flutter_lints` como dependência de desenvolvimento do workspace.
- Os avisos `LICENSE`, `AUTHORS` e `PATENTS` foram copiados da raiz do repositório original.
- O `.gitignore` original foi preservado, permitindo versionar `pubspec.lock` para fixar as dependências do aplicativo. O `.gitattributes` original também foi preservado.
- O README foi adaptado para os comandos e caminhos do repositório independente.
- O Flutter atualizou os registros CMake gerados de plugins em Linux e Windows para incluir a dependência FFI transitiva jni das dependências resolvidas.

O código Dart do app, do servidor e dos testes permanece igual ao commit de origem. Para incorporar atualizações futuras, execute o workflow **Sync Compass upstream** pelo GitHub. A automação refaz a extração no runner e abre um PR com o histórico original, preservando a ancestralidade. Os registros deste documento descrevem a extração inicial; cada PR de sincronização registra o novo commit de origem.

## Validação da extração

Executada com Flutter 3.50.2 e Dart 3.14.2:

- `flutter pub get` na raiz: sucesso.
- `flutter analyze --no-pub` em `app/`: sem problemas.
- `flutter test --no-pub` em `app/`: 67 testes passaram.
- `dart analyze` em `server/`: sem problemas.
- `dart test` em `server/`: 13 testes passaram.

As suítes de integração que exigem dispositivo não foram executadas nesta extração.