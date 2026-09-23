Bootstrap admin:

docker compose --profile seed run --rm seed

10,000 virtual users:

docker compose run --rm --no-deps migrate \
  sh -c 'pnpm --filter api db:seed:virtual-users'