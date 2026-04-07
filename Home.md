Welcome to the near-dns wiki!


correct run command for mainnet, and bind to device
```sh
# Start with mainnet RPC
docker run -d --name near-dns \
  -p 5355:53/udp \
  -p 5355:53/tcp \
  frolvlad/near-dns \
  --bind 0.0.0.0:53 \
  --rpc-url https://rpc.mainnet.near.org
```