---
name: swapper-deposit-sdk
description: >
  Add a deposit, top-up or "Get more" / "Add funds" button to a web app with the
  Swapper Finance deposit widget (@swapper-finance/deposit-sdk). Users pay with any
  token on any chain, by card or Apple Pay, from an exchange (QR / deposit address),
  from a connected wallet, or from a Polymarket or perp DEX balance; the app receives
  one token on one chain. No API key or sign-up needed. Use when a developer asks to
  accept crypto deposits, add an onramp, let users fund an account or top up a token,
  or build a deposit page in React, Next.js, Vite or plain HTML.
---

# Swapper deposit widget for app developers

Swapper Finance Direct Deposits is a permissionless deposit SDK. The developer sets
where funds must arrive (chain, token, wallet). The user picks how to pay. Swapper
swaps and bridges everything into that token on that chain.

- Docs: https://docs.swapper.finance (index for agents: https://docs.swapper.finance/llms.txt)
- npm: https://www.npmjs.com/package/@swapper-finance/deposit-sdk

## When to use

- "Add a deposit / top-up / add funds / get more button"
- "Let users fund their account in USDC on Base from any chain"
- "Accept crypto deposits in my React / Next.js app"
- "Let users pay by card or from Binance, not only from a wallet"
- "Deposit, then stake / supply / deposit into a vault in one flow"

Do not use it for withdrawals or payouts. For a fully custom UI with no widget, use
the typed API client in the same package (`SwapperApiClient`, see the docs, API v1).

## What you need

Three values. All are strings.

| Option | Example | Meaning |
| --- | --- | --- |
| `dstChainId` | `"8453"` | Chain where funds must arrive (Base). |
| `dstTokenAddr` | `"0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"` | Token to receive (USDC on Base). Native token on EVM chains: `"0x0000000000000000000000000000000000000000"`. |
| `depositWalletAddress` | the user's or the app's address | Wallet that receives the funds. |

`integratorId` is optional. Leave it out to run as an unregistered integration. Add
the developer's own id (sign up at https://swapper.finance/dashboard) only when they
want webhooks, deposit stats in the dashboard or saved branding. Never invent an id
and never copy one from another project.

Install:

```bash
npm install @swapper-finance/deposit-sdk
```

## Recipe 1: a button that opens the deposit modal

```ts
import { SwapperModal } from "@swapper-finance/deposit-sdk";

const modal = new SwapperModal({
  dstChainId: "8453",
  dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
  depositWalletAddress: userAddress,
  // integratorId: "your-integrator-id", // optional – needed for webhooks and dashboard stats
});

document.querySelector("#deposit")!.addEventListener("click", () => modal.open());
```

Create one modal and reopen it. Closing only hides the widget, so calling
`openSwapperModal()` on every click leaves another hidden widget on the page each time.
If the address changes, pass it on open: `modal.open({ depositWalletAddress: newAddress })`.

## Recipe 2: React, widget inline on the page

Create the widget once and destroy it on unmount (React Strict Mode mounts twice).

```tsx
import { useEffect, useRef } from "react";
import { SwapperIframe } from "@swapper-finance/deposit-sdk";

export function DepositWidget({ address }: { address: string }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const swapperRef = useRef<SwapperIframe | null>(null);

  useEffect(() => {
    if (!containerRef.current || swapperRef.current) return;
    swapperRef.current = new SwapperIframe({
      container: containerRef.current,
      dstChainId: "8453",
      dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      depositWalletAddress: address,
    });
    return () => {
      swapperRef.current?.destroy();
      swapperRef.current = null;
    };
  }, []);

  // Address changed later? Patch the live widget instead of recreating it.
  useEffect(() => {
    swapperRef.current?.updateConfig({ depositWalletAddress: address });
  }, [address]);

  return <div ref={containerRef} />;
}
```

## Recipe 3: React and Next.js, a deposit button

Copy this hook into the project, for example `hooks/useSwapperDeposit.ts`. It loads the
widget in the background once there is a receiving address, reuses one modal for every
click and cleans up on unmount. The SDK is imported inside an effect, so it never runs on
the server ("window is not defined").

```tsx
"use client";

import { useCallback, useEffect, useRef } from "react";
import type { AnySigner, SwapperConfig, SwapperModal } from "@swapper-finance/deposit-sdk";

// Values you can change per click. Data only: callbacks and the wallet are set once.
type DepositPatch = Partial<
  Pick<
    SwapperConfig,
    "dstChainId" | "dstTokenAddr" | "depositWalletAddress" | "supportedDepositOptions" | "minDepositUsd" | "maxDepositUsd"
  >
>;

export function useSwapperDeposit(config: SwapperConfig) {
  const modalRef = useRef<SwapperModal | null>(null);
  const signerRef = useRef<AnySigner | null>(null);
  const configRef = useRef(config);
  configRef.current = config;
  const hasAddress = Boolean(config.depositWalletAddress);

  // Load the widget in the background once there is an address to receive funds.
  useEffect(() => {
    if (!hasAddress) return;
    let cancelled = false;
    import("@swapper-finance/deposit-sdk").then(({ preloadSwapperModal }) => {
      if (cancelled) return;
      modalRef.current = preloadSwapperModal(configRef.current);
      // A wallet set before the widget finished loading.
      if (signerRef.current) modalRef.current.updateSigner(signerRef.current);
    });
    return () => {
      cancelled = true;
      modalRef.current?.destroy();
      modalRef.current = null;
    };
  }, [hasAddress]);

  // Keep the destination in sync when props change.
  const { dstChainId, dstTokenAddr, depositWalletAddress } = config;
  useEffect(() => {
    modalRef.current?.updateConfig({ dstChainId, dstTokenAddr, depositWalletAddress });
  }, [dstChainId, dstTokenAddr, depositWalletAddress]);

  // Opens the widget. Pass a patch to change the token or chain for this click.
  const open = useCallback((patch?: DepositPatch) => modalRef.current?.open(patch), []);
  const close = useCallback(() => modalRef.current?.close(), []);
  // Hand the widget the wallet your app already connected (or null to disconnect).
  const setSigner = useCallback((signer: AnySigner | null) => {
    signerRef.current = signer;
    modalRef.current?.updateSigner(signer);
  }, []);

  return { open, close, setSigner };
}
```

Then call `open()` from any button. In the Next.js App Router, keep `"use client"` at the
top of the file.

```tsx
"use client";

import { useSwapperDeposit } from "@/hooks/useSwapperDeposit";

export function DepositButton({ address }: { address: string }) {
  const { open } = useSwapperDeposit({
    dstChainId: "8453",
    dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    depositWalletAddress: address,
  });

  return <button onClick={() => open()}>Deposit</button>;
}
```

## Recipe 4: a "Get more" button next to every token

Uses the hook from recipe 3. One hook for the whole list; each button opens the same
loaded widget with its own token.

```tsx
"use client";

import { useSwapperDeposit } from "@/hooks/useSwapperDeposit";

type Row = { symbol: string; chainId: string; address: string };

export function Portfolio({ owner, rows }: { owner: string; rows: Row[] }) {
  const { open } = useSwapperDeposit({
    dstChainId: "8453",
    dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    depositWalletAddress: owner,
  });

  return (
    <ul>
      {rows.map((t) => (
        <li key={`${t.chainId}:${t.address}`}>
          {t.symbol}
          <button onClick={() => open({ dstChainId: t.chainId, dstTokenAddr: t.address })}>
            Get more
          </button>
        </li>
      ))}
    </ul>
  );
}
```

`open()` takes data only (chain, token, address). Set `onEvent` in the hook config and the
wallet with `setSigner`.

## Recipe 5: reuse the wallet the app already connected (wagmi / viem)

Without this, the widget shows its own "Connect wallet" step. With it, the user is already
connected and the widget follows account switches. Uses the hook from recipe 3. Pass the
viem wallet client to `setSigner`; ethers v5/v6 signers work too.

```tsx
"use client";

import { useEffect } from "react";
import { useAccount, useWalletClient } from "wagmi";
import { useSwapperDeposit } from "@/hooks/useSwapperDeposit";

export function DepositWithWallet() {
  const { address } = useAccount();
  const { data: walletClient } = useWalletClient();
  const { open, setSigner } = useSwapperDeposit({
    dstChainId: "8453",
    dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    depositWalletAddress: address ?? "",
  });

  useEffect(() => {
    setSigner(walletClient ?? null);
  }, [walletClient, setSigner]);

  return (
    <button disabled={!address} onClick={() => open()}>
      Deposit
    </button>
  );
}
```

Without React, call `modal.updateSigner(walletClient)` when the wallet connects or changes.

## Know when a deposit landed

In the browser, listen for `transaction_success` (update the UI, show a toast):

```ts
import { SwapperModal, WidgetEventName } from "@swapper-finance/deposit-sdk";
import type { TransactionSuccessPayload } from "@swapper-finance/deposit-sdk";

const modal = new SwapperModal({
  dstChainId: "8453",
  dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
  depositWalletAddress: userAddress,
  onEvent: (event) => {
    if (event.type === WidgetEventName.TRANSACTION_SUCCESS) {
      const p = event.data as TransactionSuccessPayload;
      console.log("Deposit done", p.depositOption, p.amountReceived, p.txHash);
    }
  },
});
```

To credit a balance on the server, use the `transaction.completed` webhook. It is the
source of truth even if the user closes the tab, and it needs the developer's own
integratorId (webhooks are set up in the dashboard). Docs:
https://docs.swapper.finance/tracking-deposits/webhooks

## Choose which payment methods appear

```ts
supportedDepositOptions: ["transferCrypto", "depositWithCash", "walletDeposit"]
```

Defaults: `transferCrypto` (QR / deposit address, works from any exchange),
`depositWithCash` (card, Apple Pay, bank) and `walletDeposit`. Opt-in:
`depositFromPolymarket` and `depositFromPerps` (balance on a supported perp DEX).

## Deposit, then call a contract

To stake, supply or deposit into a vault right after the swap, pass
`customContractCalls`. If any call reverts, the whole flow reverts. Read
https://docs.swapper.finance/widget-integration/custom-contract-calls before writing
the calldata.

## Common mistakes

- Chain ids are strings: `"8453"`, not `8453`. Solana uses `"mainnet-beta"`.
- On EVM chains the native token is `0x0000000000000000000000000000000000000000`, not the
  wrapped token. On Solana, SOL is `So11111111111111111111111111111111111111111`. For other
  networks, read `nativeToken` from the live chain list below.
- Importing or creating the widget during server rendering in Next.js. Keep it in a
  `"use client"` component and import it inside an effect or a click handler.
- Creating a new widget on every render or every click. Create once, destroy on unmount, patch with
  `updateConfig()` or `open(patch)`.
- Hardcoding someone else's `integratorId`. Leave it out unless the developer has their own.
- Crediting users only from the browser event. Use the webhook for anything that
  moves money in your backend.

## Links

- Quick Start: https://docs.swapper.finance/getting-started/quick-start
- Configuration reference: https://docs.swapper.finance/widget-integration/configuration
- Modal and inline embed: https://docs.swapper.finance/widget-integration/modal-and-embed
- Connecting a wallet: https://docs.swapper.finance/widget-integration/connecting-a-wallet
- Widget events: https://docs.swapper.finance/tracking-deposits/widget-events
- Supported chains (live list): https://swapper.finance/api/v1/chains
