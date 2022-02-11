# On Firefox

The beta version of Plus extension for firefox can be downloaded from [here](https://github.com/Nick-1979/polkadot-Js-Plus-extension/raw/master/packages/extension-plus/addon/plus-0.1.xpi)
 - open downloaded file with firefox


# Development version

Steps to build the extension and view your changes in a browser:

1. Build via `yarn build` or `yarn watch`
2. Install the extension
  - Chrome:
    - go to `chrome://extensions/`
    - ensure you have the Development flag set
    - "Load unpacked" and point to `packages/extension/build`
    - if developing, after making changes - refresh the extension
  - Firefox:
    - go to `about:debugging#addons`
    - check "Enable add-on debugging"
    - click on "Load Temporary Add-on" and point to `packages/extension/build/manifest.json`
    - if developing, after making changes - reload the extension


Once added, you can create an account (via a generated seed) or import via an existing seed.

## Testing

* Test on Westend blockchain is possible via the provided add-on. To receive some westies (Westend's native token) for a created account use [Westend Faucet](https://matrix.to/#/#westend_faucet:matrix.org)

* To build the extension on your own, Westend genesis and info needs to be added to the corresponding files:

    1. add genesis of wetend to '@polkadot/networks/default.js': 
> > > > westend:['0xe143f23803ac50e8f6f8e62695d1ce9e4e1d68aa36c1cd2cfd15340213f3423e'] 

    2. add network info of westend to '@polkadot/networks/substrate.js':

 > > > > {
> > > >     decimals: [12],
> > > >     displayName: 'Westend', 
> > > >     network: 'westend',
> > > >     prefix: 42,
> > > >     standardAccount: '*25519',
> > > >     symbols: ['WND'],
> > > >     website: 'https://polkadot.network'
> > > >   }

* To run unit tests use: 
`yarn test:plus`