Bootstrap admin:

docker compose run --rm --no-deps migrate \
  sh -c 'pnpm --dir apps/api exec prisma db seed'

10,000 virtual users:

docker compose run --rm --no-deps migrate \
  sh -c 'pnpm --filter api db:seed:virtual-users'