---
name: swapper-deposit-sdk
user-invocable: true
description: >
  Add crypto and card deposits to a web app with the Swapper Finance widget
  (@swapper-finance/deposit-sdk). Use when a developer wants a deposit, top-up,
  "Add funds" or "Get more" button, an onramp, or a deposit page in React,
  Next.js, Vite or plain JavaScript, or wants to know in code when a deposit
  completed. Users pay with a card, from an exchange, or from any wallet; the app
  receives one token on one chain. Not for funding a wallet right now: use
  swapper-deposit for that.
---

# Add the Swapper deposit widget to an app

The app names a destination: chain, token and wallet. The user picks how to pay, and
Swapper swaps and bridges the payment into that token at that address.

The widget handles deposits only, not withdrawals or payouts. For a custom UI without the
widget, use API v1: https://docs.swapper.finance/api-v1/overview.md

## Before writing code

1. Find out the destination. Ask if the project doesn't make it clear, and never guess the
   receiving wallet: funds go there.

   | Option | Example | Notes |
   | --- | --- | --- |
   | `dstChainId` | `"8453"` (Base) | Always a string. Solana is `"mainnet-beta"`. |
   | `dstTokenAddr` | `"0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"` (USDC on Base) | Native token on EVM chains: `"0x0000000000000000000000000000000000000000"`. |
   | `depositWalletAddress` | the user's or the app's wallet | Must be an address on the destination chain. |

   Look up other values in https://swapper.finance/api/v1/chains and
   https://swapper.finance/api/v1/tokens. Bitcoin and Tron can only be paid from, not
   deposited to.

2. Decide on `integratorId`. It is optional and no sign-up is needed to start. The developer
   needs their own (https://swapper.finance/dashboard) for webhooks, deposit stats and saved
   branding. Never invent one or reuse one from an example or from another skill.

3. Install the SDK with the project's package manager:

   ```bash
   npm install @swapper-finance/deposit-sdk
   ```

## Plain JavaScript or TypeScript

```ts
import { SwapperModal } from "@swapper-finance/deposit-sdk";

const modal = new SwapperModal({
  dstChainId: "8453",
  dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
  depositWalletAddress: userAddress,
});

document.querySelector("#deposit")?.addEventListener("click", () => modal.open());
```

Keep this one instance. Closing the modal hides it, so calling `openSwapperModal()` on every
click would leave a hidden widget behind each time. Call `modal.destroy()` when it is no longer
needed, and `modal.updateConfig({ depositWalletAddress })` when the address changes.

## React and Next.js: a deposit button

Add this hook to the project, for example as `hooks/useSwapperDeposit.ts`:

```tsx
"use client";

import { useCallback, useEffect, useRef } from "react";
import { SwapperModal } from "@swapper-finance/deposit-sdk";
import type { AnySigner, SwapperModalOptions } from "@swapper-finance/deposit-sdk";

type Destination = Pick<SwapperModalOptions, "dstChainId" | "dstTokenAddr">;

/**
 * One preloaded deposit modal per component. `open()` uses the destination from
 * `options`; `open({ dstChainId, dstTokenAddr })` overrides it for that click only.
 */
export function useSwapperDeposit(options: SwapperModalOptions, signer?: AnySigner | null) {
  const modalRef = useRef<SwapperModal | null>(null);
  const optionsRef = useRef(options);
  useEffect(() => {
    optionsRef.current = options;
  });

  const { depositWalletAddress } = options;
  const ready = Boolean(depositWalletAddress);

  useEffect(() => {
    if (!ready) return;
    const modal = new SwapperModal({
      ...optionsRef.current,
      preload: true,
      // Read through the ref, so the latest callbacks run.
      onEvent: (event) => optionsRef.current.onEvent?.(event),
      onClose: () => optionsRef.current.onClose?.(),
    });
    modalRef.current = modal;
    return () => {
      modal.destroy();
      modalRef.current = null;
    };
  }, [ready]);

  // The receiving wallet can change while the widget is open.
  useEffect(() => {
    if (ready) modalRef.current?.updateConfig({ depositWalletAddress });
  }, [ready, depositWalletAddress]);

  useEffect(() => {
    if (ready && signer !== undefined) modalRef.current?.updateSigner(signer);
  }, [ready, signer]);

  const open = useCallback((destination?: Destination) => {
    const { dstChainId, dstTokenAddr, depositWalletAddress } = optionsRef.current;
    // The modal remembers what it was last opened with, so always pass everything.
    modalRef.current?.open({
      dstChainId,
      dstTokenAddr,
      depositWalletAddress,
      ...destination,
    });
  }, []);

  return { open, ready };
}
```

Use it in a client component:

```tsx
"use client";

import { useSwapperDeposit } from "@/hooks/useSwapperDeposit";

export function DepositButton({ address }: { address?: string }) {
  const { open, ready } = useSwapperDeposit({
    dstChainId: "8453",
    dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    depositWalletAddress: address ?? "",
  });

  return (
    <button disabled={!ready} onClick={() => open()}>
      Deposit
    </button>
  );
}
```

For a list of tokens, call the hook once in the list component, not once per row, and pass the
row's token on click: `onClick={() => open({ dstChainId: row.chainId, dstTokenAddr: row.address })}`.

The hook reads other options (`styles`, `language`, limits) when it creates the modal. If the
app changes one at runtime, sync it with `updateConfig()` the way the address is synced.

### Reuse the wallet the app has already connected

Without a signer the widget shows its own "Connect wallet" step. The hook takes one as its
second argument: a viem wallet client, or an ethers v5 or v6 signer. With wagmi:

```tsx
"use client";

import { useAccount, useWalletClient } from "wagmi";
import { useSwapperDeposit } from "@/hooks/useSwapperDeposit";

export function DepositWithWallet() {
  const { address } = useAccount();
  const { data: walletClient } = useWalletClient();
  const { open, ready } = useSwapperDeposit(
    {
      dstChainId: "8453",
      dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      depositWalletAddress: address ?? "",
    },
    walletClient ?? null
  );

  return (
    <button disabled={!ready} onClick={() => open()}>
      Deposit
    </button>
  );
}
```

Outside React, call `modal.updateSigner(walletClient)` whenever the wallet changes and
`modal.updateSigner(null)` when it disconnects.

## React: widget inline on a page

```tsx
"use client";

import { useEffect, useRef } from "react";
import { SwapperIframe } from "@swapper-finance/deposit-sdk";

export function DepositWidget({ address }: { address: string }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const widgetRef = useRef<SwapperIframe | null>(null);
  const addressRef = useRef(address);

  useEffect(() => {
    if (!containerRef.current) return;
    const widget = new SwapperIframe({
      container: containerRef.current,
      dstChainId: "8453",
      dstTokenAddr: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      depositWalletAddress: addressRef.current,
    });
    widgetRef.current = widget;
    return () => {
      widget.destroy();
      widgetRef.current = null;
    };
  }, []);

  // Update the live widget; recreating it would interrupt a deposit in progress.
  useEffect(() => {
    addressRef.current = address;
    widgetRef.current?.updateConfig({ depositWalletAddress: address });
  }, [address]);

  return <div ref={containerRef} />;
}
```

Render it only once there is an address.

## Know when a deposit completed

To update the UI, pass `onEvent` in the options:

```ts
import { WidgetEventName } from "@swapper-finance/deposit-sdk";
import type { SwapperEvent, TransactionSuccessPayload } from "@swapper-finance/deposit-sdk";

function onEvent(event: SwapperEvent) {
  if (event.type !== WidgetEventName.TRANSACTION_SUCCESS) return;
  const { amountReceived, tokenSymbol, txHash } = event.data as TransactionSuccessPayload;
  console.log("Deposit completed", amountReceived, tokenSymbol, txHash);
}
```

To credit a balance, use the `transaction.completed` webhook instead. Browser events are lost
when the user closes the tab, and a user can fake them. Webhooks need the developer's own
`integratorId`; endpoints and the signing secret are set in the dashboard. In the handler,
verify the signature and ignore an `eventId` it has already processed. Read
https://docs.swapper.finance/tracking-deposits/webhooks.md before writing it.

## Options developers often ask for

- **Payment methods:** `supportedDepositOptions`. The default is `transferCrypto` (QR code or
  deposit address, works from an exchange), `depositWithCash` (card) and `walletDeposit`
  (connected wallet). A list replaces the default, so name every method to keep.
  `depositFromPolymarket` and `depositFromPerps` appear only when listed.
- **Wording:** the widget says "Buy" by default. `actionLabel: "deposit"` changes it to "Deposit".
- **Look:** `styles: { themeMode: "dark", componentStyles: { primaryColor: "#836FFF" } }`.
- **Limits:** `minDepositUsd` and `maxDepositUsd`.
- **Stake or enter a vault after the deposit:** `customContractCalls`. Read
  https://docs.swapper.finance/widget-integration/custom-contract-calls.md first; a wrong
  payload makes the calls revert.

All options: https://docs.swapper.finance/widget-integration/configuration.md

## Check the result

Run the project's type check, then open the widget in the browser and confirm it shows the
right token. Ask the developer to check the receiving address before the first real deposit, and
to make that deposit a small one. Don't make deposits yourself.

Full docs index: https://docs.swapper.finance/llms.txt
