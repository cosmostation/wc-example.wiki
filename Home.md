# Cosmostation WalletConnect, Extension Guide

## WalletConnect, Mobile Deep Link
### Connect
init
```
export async function connect() {
  const connector = new WalletConnect({
    bridge: 'https://bridge.walletconnect.org',
    signingMethods: ['keplr_enable_wallet_connect_v1', 'keplr_sign_amino_wallet_connect_v1'],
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

### Enable

message
```
export function getEnableRequest(chainIds) {
  return {
    id: payloadId(),
    jsonrpc: '2.0',
    method: 'keplr_enable_wallet_connect_v1',
    params: chainIds,
  };
}
```
example
```
  const enable = useCallback(() => {
    if (connector) {
      const request = keplrWalletConnect.getEnableRequest([CHAIN_ID]);
      connector.sendCustomRequest(request)
        .then((response) => {
          console.log(response);
          setEnabled(true);
        }).catch((error) => {
          console.error(error);
          alert(error.message);
          setEnabled(false);
        });
    }
  }, [connector]);
```

### Get Key

message
```
export function getKeyRequest(chainIds) {
  return {
    id: payloadId(),
    jsonrpc: '2.0',
    method: 'keplr_get_key_wallet_connect_v1',
    params: chainIds,
  };
}
```

example
```
const getAccounts = useCallback(() => {
    if (connector) {
      const request = keplrWalletConnect.getKeyRequest([CHAIN_ID]);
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
    method: 'keplr_sign_amino_wallet_connect_v1',
    params: [chainId, signer, signDoc],
  };
}
```

example
```
const signDoc = makeAminoSignDoc([message], fee, CHAIN_ID, '', accountNumber, sequence);

const request = keplrWalletConnect.getSignAminoRequest(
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
### Connect
```
import { isInstalled } from 'cosmostation-chrome-extension-client';
import { addChain, requestAccount, signAmino, supportedChainNames } from 'cosmostation-chrome-extension-client/tendermint';

const extensionConnect = useCallback(() => {
    setExtensionConnected(isInstalled());
}, []);
```

### Enable
```
const getExtensionAccounts = useCallback( async () => {
    if(isInstalled()) {
      try {
        const supportedChains = await supportedChainNames();

        if(![...supportedChains.official, ...supportedChains.unofficial].includes(CHAIN_NAME)) {
          await addChain({
            chainId: CHAIN_ID,
            chainName: CHAIN_NAME,
            addressPrefix:'cre',
            baseDenom: DENOM,
            displayDenom: DISPLAY_DENOM,
            restURL: 'https://lcd-office.cosmostation.io/mooncat-1-1',
          })
        }

        const accountInfo = await requestAccount(CHAIN_NAME);

        setExtensionAddress(accountInfo.address)

      } catch(e) {
        console.log(e);
      }
    }
  }, []);		
```

### Sign Amino
```
signAmino(CHAIN_NAME, signDoc)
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
```