# Rate That Movie

App Flutter para descobrir filmes em cartaz, buscar no catálogo e consultar detalhes. Os dados de filmes vêm do [TMDB](https://www.themoviedb.org/).

![Proposta de marca Rate That Movie em temas claro e escuro](docs/design/brand/rtm-brand-preview.png)

*Proposta de identidade visual. A imagem não é uma captura do aplicativo.*

## O que dá para experimentar

- Navegar pelos filmes em cartaz, com paginação.
- Buscar filmes por título.
- Abrir a ficha de um filme e consultar sua nota e sinopse.

O projeto está em desenvolvimento. Avaliações próprias, favoritos e compartilhamento fazem parte do [plano de produto](https://github.com/lzerodev/movie_app/blob/feature/monorepo-foundation/docs/PRODUCT_AND_DESIGN_PLAN.md).

## Screenshots

As capturas do app ainda não estão versionadas nesta branch. O [guia de captura](screenshots/README.md) descreve as três telas que compõem a primeira galeria e como registrar o build usado.

## Rode localmente

Na branch `main`, o projeto Flutter fica na raiz. Você precisa de um Flutter compatível com as restrições de Dart do [pubspec.yaml](pubspec.yaml), um dispositivo ou emulador configurado e uma chave do TMDB para desenvolvimento.

```bash
git clone https://github.com/lzerodev/movie_app.git
cd movie_app
cp lib/core/utils/secrets.dart.example lib/core/utils/secrets.dart
```

No PowerShell, use `Copy-Item` no lugar de `cp`.

1. Em `lib/core/utils/secrets.dart`, substitua `YOUR_TMDB_API_KEY` pela sua chave de desenvolvimento do TMDB. Na `main`, o catálogo e a busca leem `AppSecrets.tmdbApiKey` desse arquivo. Configurar só o `.env` não basta.
2. Crie também um `.env` na raiz com `TMDB_API_KEY=<a mesma chave de desenvolvimento>` (sem os sinais `<` e `>`). O Flutter empacota esse arquivo como asset, e o app o lê na inicialização.

Os dois arquivos locais são ignorados pelo Git. Deixe apenas o valor de exemplo em `secrets.dart.example`.

```bash
flutter pub get
flutter devices
flutter run -d <id-do-dispositivo>
```

Não versione a chave nem distribua um build com credenciais privadas. Configuração empacotada em um cliente Flutter pode ser extraída.

## Arquitetura e testes

O código separa domínio, dados e apresentação por funcionalidade. Usa BLoC para o estado da interface, Dio para chamadas HTTP e o padrão Result para representar sucesso e falha.

```bash
flutter analyze
flutter test
```

Esta branch inclui testes de casos de uso e de BLoC. As [notas de migração da interface](docs/UI_MIGRATION.md) e o [histórico de mudanças](CHANGELOG.md) ficam separados da apresentação do projeto.

A [branch do monorepo](https://github.com/lzerodev/movie_app/tree/feature/monorepo-foundation) organiza o Flutter em `frontend/` e introduz uma base de API em NestJS. Ela tem instruções próprias; a API nova ainda não serve o catálogo do app.
