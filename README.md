# bootcamp-binance-blockchain
Criacao de uma criptomoeda


# 1) Resumo do fluxo

1. Instalar Ganache (desktop) e rodá-lo → rede local com contas e ETH de teste.
2. Instalar/Configurar MetaMask (extensão do navegador) e conectar à rede do Ganache (Custom RPC).
3. Escrever contrato ERC-20 em Solidity (vou dar código pronto).
4. Abrir Remix, colar o contrato, compilar.
5. Deployar o contrato na rede do Ganache (via **Injected Web3** com MetaMask conectado à Ganache ou via Web3 Provider apontando para [http://127.0.0.1:7545](http://127.0.0.1:7545)).
6. Receber o endereço do contrato e ABI.
7. Adicionar o token no MetaMask usando o endereço do contrato (para cada conta desejada).
8. Fazer transferências entre contas usando MetaMask (UI de enviar token) ou chamando `transfer` no Remix.
9. Verificar saldos e transações (Ganache mostra txs e Remix/MetaMask mostram confirmacoes).

---

# 2) Pré-requisitos & instalações

* **Ganache (GUI)** — recomendo a versão desktop (Truffle Suite). Baixar e instalar.
* **MetaMask** — extensão no Chrome/Firefox/Edge.
* **Remix IDE** — use [https://remix.ethereum.org](https://remix.ethereum.org) (no navegador). (Não precisa instalar nada local para Remix).
* Navegador com MetaMask (mesmo navegador onde abrirá Remix).
* (Opcional) Node.js + npm se quiser scripts com ethers/web3 depois.

> Obs.: tudo será feito **localmente** na rede do Ganache — não gaste ETH real.

---

# 3) Configurar Ganache

1. Abra o Ganache Desktop.
2. Crie um novo workspace ou “Quickstart Ethereum” — Ganache vai abrir uma rede local, normalmente em `http://127.0.0.1:7545` (porta padrão) e fornece várias contas com chaves privadas e ETH de teste.
3. Anote/expanda as contas (endereços) e suas chaves privadas — você usará essas contas no MetaMask (importar conta).

Dados típicos do Ganache:

* RPC: `HTTP://127.0.0.1:7545`
* Chain ID: geralmente `1337` (ou `5777` em versões antigas). Verifique no Ganache (no topo ou nas configurações).

---

# 4) Configurar MetaMask para conectar ao Ganache

1. Abra MetaMask → clique no avatar → **Settings > Networks > Add Network** (ou “Add custom RPC”).

2. Preencha:

   * Network Name: `Ganache Local` (ou outro nome)
   * New RPC URL: `http://127.0.0.1:7545`
   * Chain ID: copie o `chainId` do Ganache (ex.: `1337` ou `5777`)
   * Currency Symbol: `ETH`
   * Block explorer URL: (deixe vazio)

3. Salve. Selecione essa rede no MetaMask.

4. Importe contas do Ganache para MetaMask (para poder operar com elas):

   * Em Ganache, copie a **private key** de uma conta.
   * Em MetaMask: perfil → **Import Account** → cole a private key → importar. Faça isso para 2–3 contas para testar transferências entre elas.
   * Cada conta importada terá ETH de teste (vindo do Ganache).

---

# 5) Código Solidity — ERC-20 mínimo (exemplo)

Copie o contrato abaixo e cole em Remix num arquivo `MyToken.sol`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract MyToken {
    string public name = "MeuToken";
    string public symbol = "MTK";
    uint8 public decimals = 18;
    uint256 public totalSupply;

    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);

    constructor(uint256 initialSupply) {
        // initialSupply deve ser passado já multiplicado por 10**decimals
        totalSupply = initialSupply;
        balanceOf[msg.sender] = initialSupply;
        emit Transfer(address(0), msg.sender, initialSupply);
    }

    function transfer(address to, uint256 value) public returns (bool) {
        require(balanceOf[msg.sender] >= value, "saldo insuficiente");
        balanceOf[msg.sender] -= value;
        balanceOf[to] += value;
        emit Transfer(msg.sender, to, value);
        return true;
    }

    function approve(address spender, uint256 value) public returns (bool) {
        allowance[msg.sender][spender] = value;
        emit Approval(msg.sender, spender, value);
        return true;
    }

    function transferFrom(address from, address to, uint256 value) public returns (bool) {
        require(balanceOf[from] >= value, "saldo insuficiente (from)");
        require(allowance[from][msg.sender] >= value, "allowance insuficiente");
        allowance[from][msg.sender] -= value;
        balanceOf[from] -= value;
        balanceOf[to] += value;
        emit Transfer(from, to, value);
        return true;
    }
}
```

**Observações importantes:**

* Este é um **ERC-20 mínimo** (suficiente para testes). Para produção use a biblioteca oficial OpenZeppelin para segurança.
* `constructor` recebe `initialSupply` — lembre de enviar o valor multiplicado por `10**decimals`.

  * Ex.: se quiser 1.000 tokens com `decimals = 18`, passe `1000 * 10**18 = 1000000000000000000000`.

---

# 6) Compilar no Remix

1. Abra Remix → aba **Solidity Compiler**.
2. Selecionar versão do compilador: `0.8.19` (ou compatível com `pragma`).
3. Cole `MyToken.sol` e clique em **Compile** → verifique que compilou sem erros.

---

# 7) Deploy via Remix para Ganache (duas opções)

## Opção A — Deploy usando **Injected Web3** (MetaMask conectado ao Ganache)

1. Em MetaMask, selecione a rede Ganache local.
2. Em Remix → aba **Deploy & Run Transactions** → Environment: **Injected Web3**. Remxi mostrará o endereço da conta que o MetaMask está usando.
3. No campo `initialSupply` do constructor coloque, por exemplo `1000000000000000000000` (para 1.000 tokens com 18 decimais).
4. Clique **Deploy** → MetaMask pedirá confirmação, clique **Confirm**.
5. Após mineração (local e instantâneo), você verá o contrato em **Deployed Contracts** com o endereço.

## Opção B — Deploy usando **Web3 Provider** apontando para Ganache

1. Em Remix → Environment: **Web3 Provider** → inserir `http://127.0.0.1:7545`.
2. Remix pedirá conexão com Ganache; se Ganache estiver rodando, Remix usará a conta 0 do Ganache (ou pedirá chave) — frequentemente você precisa desbloquear/usar a chave privada; por isso a opção Injected Web3+MetaMask é mais simples.

---

# 8) Verificar o contrato e pegar endereço + ABI

* Após deploy, anote **endereço do contrato** (ex.: `0xAbC...`).
* Em Remix, você também pode copiar a **ABI** do compilador (na aba do contrato compilado) — útil se for usar scripts ou interfaces.

---

# 9) Adicionar token no MetaMask

Para cada conta no MetaMask que você quer ver o saldo do token:

1. Abra MetaMask → **Assets** → **Import tokens**.
2. Em **Token Contract Address** cole o endereço do contrato (deploy). O MetaMask geralmente preenche `Token Symbol` e `Decimals` automaticamente; caso não, informe `MTK` e `18`.
3. Confirme. Agora a conta mostrará o saldo inicial (o dono do deploy recebeu o `initialSupply`).

---

# 10) Transferir tokens entre contas usando MetaMask

Atualmente a UI do MetaMask permite enviar tokens diretamente:

1. Selecione a conta que tem tokens (a conta que recebeu no `constructor`).
2. Na aba **Assets**, clique no token `MTK` → **Send**.
3. Em **Recipient address**, cole o endereço da outra conta (importada do Ganache).
4. Em **Amount**, coloque o número de tokens (por ex.: `10`). MetaMask converte automaticamente considerando `decimals`.
5. Clique **Next** e **Confirm**. MetaMask vai criar e assinar a transação `transfer` do token (isto funciona somente se o token implementa `transfer` corretamente — nosso contrato tem `transfer`).
6. A transação será processada localmente pelo Ganache — abra o Ganache para ver a transação minerada, e verifique os saldos no MetaMask.

Se a versão do MetaMask não suportar diretamente envio do token (algumas versões antigas/temas diferentes): use o Remix -> seção **Deployed Contracts** -> abra o contrato -> `transfer` -> preencha `to` (endereço) e `value` (valor em wei de token, i.e., multiplicado por 10**18) -> execute com a conta correta escolhida no Remix (Injected Web3) e confirme no MetaMask.

**Importante sobre valores (decimals):**

* Se `decimals = 18`, para enviar 1 token use `1000000000000000000` (1 * 10^18).
* Em MetaMask ao digitar `1` ele interpreta automaticamente como 1 token (com base em decimals). Em Remix, você deve passar o inteiro em `wei` (multiplicado por 10^decimals).

Exemplo de transferência via Remix:

* `to` = `0x...destino`
* `value` = `1000000000000000000` (para 1 MTK)
* Clique `transact` → confirme no MetaMask.

---

# 11) Fazer "troca" entre contas (ex.: venda / swap simples)

Se por “troca” você quer apenas transferir tokens entre duas contas, o procedimento acima já faz.
Se quer um swap automatizado (ex.: exchange), aí precisa criar um contrato adicional (um simples escrow ou DEX experimental) — posso fornecer um exemplo se quiser.

---

# 12) Conferir balanços e transações

* **Ganache**: mostra lista de transações, logs e estados (útil para debug).
* **Remix**: `balanceOf(address)` função (na interface do contrato) retorna saldo (em `wei` do token).
* **MetaMask**: mostra saldo do token na UI de assets depois de adicionar o token.

Exemplo para ler saldo no Remix:

* Em **Deployed Contracts** → clique `balanceOf` → cole endereço → execute → resultado é uint (ex.: `1000000000000000000000` → converta dividindo por 10^18 = 1000 MTK).

---

# 13) Dicas, parâmetros e problemas comuns

* **Decimals confuso**: sempre calcule `value * 10**decimals` para funções que esperam uint.
* **Gas**: Ganache mina instantaneamente e gas não é um problema. MetaMask mostrará o gás estimado.
* **Chain ID mismatch**: se MetaMask reclama de chainId, confirme o chainId no Ganache e no MetaMask.
* **Conta errada selecionada**: ao executar funções em Remix com Injected Web3, Remix usa a conta atualmente ativa no MetaMask — troque a conta no MetaMask antes de executar.
* **Contrato sem `transfer` padrão**: MetaMask depende do padrão ERC-20; se o contrato não implementar corretamente `transfer`, não vai funcionar via MetaMask. Nosso contrato implementa `transfer`.
* **OpenZeppelin**: para produção, prefira `@openzeppelin/contracts/token/ERC20/ERC20.sol` e usar seus padrões já auditados.

---

# 14) Exemplos práticos (valores concretos)

* Deploy com `initialSupply = 1000000000000000000000` → dona da conta terá `1000 MTK`.
* Transferir `25 MTK` via Remix: passar `25000000000000000000` como `value` (25 × 10^18).
* Ver saldo via `balanceOf` → retorna número grande; dividir por `10**18` para formatar.

---

# 15) Passos extra (opcional): usar scripts com ethers.js para transferir

Se preferir um script Node.js para interagir:

* usar `ethers` ou `web3` com provider `http://127.0.0.1:7545`
* importar private key da conta Ganache
* conectar ao contrato com ABI + endereço e chamar `transfer(...)`.


---

# 16) Segurança & Próximos passos

* Este tutorial é para rede local/teste. Para mainnet/testnets reais, **não reutilize** o código sem melhorias e auditoria.
* Para deploy em testnets (Goerli, Sepolia etc.) você precisará de RPC públicos e ETH de teste.
* Para funcionalidades avançadas: mint/burn, pausability, roles (minter), use OpenZeppelin.

---
