# rors-ecommerce-teste

Repositório de teste do deploy do e-commerce de referência do [Rust on Rails](https://github.com/novtitech/rust-on-rails) no Coolify.

Ele traz uma cópia dos crates do framework (`crates/`), da documentação embutida pelo `rors-cli` (`docs/`) e do exemplo (`examples/ecommerce/`), com a mesma estrutura de pastas do repositório do framework. O exemplo depende do framework por caminho (`path = "../../crates/rors"`), e a imagem é construída a partir da raiz por `examples/ecommerce/Dockerfile.repo`.

Não edite o framework aqui: a fonte é o repositório do Rust on Rails.

## Deploy no Coolify

1. **+ New → Resource →** este repositório **→ Build Pack "Docker Compose"**, com Base Directory `/` e Docker Compose Location `/docker-compose.yml`.
2. Na aba "Environment Variables", preencha as que o Coolify marcar como obrigatórias.
3. Faça o deploy. O `migrate` roda `db migrate` e termina; o `web` e o `worker` sobem depois dele, e o Coolify só troca o tráfego quando o `health` do web responde `200`.

O compose sobe também um PostgreSQL e um Mailpit (a interface do Mailpit pede o usuário e a senha que o Coolify gera).

## Licença

MIT OR Apache-2.0, como o Rust on Rails (`LICENSE-MIT`, `LICENSE-APACHE`).
