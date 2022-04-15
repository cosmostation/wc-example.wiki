# Cosmostation WalletConnect, Extension Guide

## WalletConnect, Mobile Deep Link
### Connect
init
```
export async function connect() {
  const connector = new WalletConnect({
    bridge: 'https://bridge.walletconnect.org',
    signingMethods: ['cosmostation_wc_keys_v1', 'cosmostation_wc_sign_amino_v1'],
    qrcodeModal: CosmostationQRCodeModal,
  });

  if (connector.connected) {
    await connector.killSession();
  }

  await connector.createSession();
  
  return connector;
}
```
example
```
const connect = async () => {
  const connector = await keplrWalletConnect.connect();
  setConnector(connector);
  connector.on("connect", (error, payload) => {
    if (error) {
      setConnected(false);
      throw error;
    }
    setConnected(true);
  });
};
```


### Get Key

message
```
export function getKeyRequest(chainIds) {
  return {
    id: payloadId(),
    jsonrpc: '2.0',
    method: 'cosmostation_wc_keys_v1',
    params: chainIds,
  };
}
```

example
```
const getAccounts = useCallback(() => {
    if (connector) {
      const request = cosmostationWalletConnect.getKeyRequest([CHAIN_ID]);
      connector.sendCustomRequest(request)
        .then((accounts) => {
          const account = _.get(accounts, 0);
          setAccount(account);
        }).catch((error) => {
          console.error(error);
          alert(error.message);
          setAccount();
        });
    }
  }, [connector]);
```

### Sign Amino

message
```
export function getSignAminoRequest(chainId, signer, signDoc) {
  return {
    id: payloadId(),
    jsonrpc: '2.0',
    method: 'cosmostation_wc_sign_amino_v1',
    params: [chainId, signer, signDoc],
  };
}
```

example
```
const signDoc = makeAminoSignDoc([message], fee, CHAIN_ID, '', accountNumber, sequence);

const request = cosmostationWalletConnect.getSignAminoRequest(
      CHAIN_ID,
      address,
      signDoc,
    );

connector.sendCustomRequest(request)
  .then((response) => {
    console.log(response);
    const signed = _.get(response, '0.signed');
    const signature = _.get(response, '0.signature');
    return broadcastTx(signed, signature);
  }).then((result) => {
    const code = _.get(result, 'code');
    if (code === 0) {
      const txHash = _.get(result, 'txhash');
      setLastTxHash(txHash);
    } else {
      const rawLog = _.get(result, 'raw_log');
      console.error(rawLog);
      alert(rawLog);
      setLastTxHash();
    }
  })
})
```


## Extension
### Init
```

import { InstallError, tendermint } from '@cosmostation/extension-client';

  const [extensionConnector, setExtensionConnector] = useState(false);
  const [extensionConnected, setExtensionConnected] = useState(false);
  const [extensionAddress, setExtensionAddress] = useState('');
  const [extensionLastTxHash, setExtensionLastTxHash] = useState();
```
### Connect
```
  const extensionConnect = useCallback(async () => {

    try {
      setExtensionConnector(await tendermint())
      setExtensionConnected(true);
    } catch {

      setExtensionConnected(false);
    }
  }, []);
```

### Enable
```
  const getExtensionAccounts = useCallback( async () => {
    try {
      const supportedChains = await extensionConnector.getSupportedChains();

      if(![...supportedChains.official, ...supportedChains.unofficial].includes(CHAIN_NAME)) {
        await extensionConnector.addChain({
          chainId: CHAIN_ID,
          chainName: CHAIN_NAME,
          addressPrefix:'cre',
          baseDenom: DENOM,
          displayDenom: DISPLAY_DENOM,
          restURL: 'https://lcd-crescent.cosmostation.io',
        })
      }

      const accountInfo = await extensionConnector.requestAccount(CHAIN_NAME);

      setExtensionAddress(accountInfo.address)

    } catch(e) {
      console.log(e);
    }
  }, [extensionConnector]);
```

### Sign Amino

```

  const extensionSend = useCallback(async () => {
    if (extensionAddress) {
      const address = extensionAddress;
      const url = `${LCD_ENDPOINT}/cosmos/auth/v1beta1/accounts/${address}`;
      axios.get(url).then((response) => {
        console.log('response:', response);
        const accountNumber = _.get(response, 'data.account.account_number');
        const sequence = _.get(response, 'data.account.sequence');
        console.log('account number:', accountNumber, 'sequence:', sequence);

        const message = makeAminoSendMessage(address, TO_ADDRESS, '100');
        const fee = {
          amount: [
            { denom: DENOM, amount: '0' }
          ],
          gas: '80000'
        };
        console.log('message:', message, 'fee:', fee);
        const signDoc = makeAminoSignDoc([message], fee, CHAIN_ID, '', accountNumber, sequence);

        extensionConnector.signAmino(CHAIN_NAME, signDoc)
          .then((response) => {
            console.log(response);
            const signed = response.signed_doc;
            const signature = response.signature;
            const pub_key = response.pub_key
            return broadcastTx(signed, { signature, pub_key });
          }).then((result) => {
            const code = _.get(result, 'code');
            if (code === 0) {
              const txHash = _.get(result, 'txhash');
              setExtensionLastTxHash(txHash);
            } else {
              const rawLog = _.get(result, 'raw_log');
              console.error(rawLog);
              alert(rawLog);
              setExtensionLastTxHash();
            }
          })
      })
    }
  }, [extensionAddress, extensionConnector]);

```