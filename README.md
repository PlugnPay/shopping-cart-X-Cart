# Shopping Cart - X-Cart Payment Modules

Easy to install payment modules for the [X-Cart](https://www.x-cart.com/) shopping cart.
**X-Cart 5.3** includes Smart Screens v2 hosted checkout.

## Downloads by X-Cart version

### X-Cart v5.3.x (current)

* **Smart Screens v2** — gateway hosted checkout
  - [Download](./X-Cart_5.3.x/xcart_5.3_ss2_module.zip)
  - Source: [./X-Cart_5.3.x/src/](./X-Cart_5.3.x/src/)
  - Docs: [package README](./X-Cart_5.3.x/README.md) · [INSTALL_SS2.txt](./X-Cart_5.3.x/INSTALL_SS2.txt) · [vendor notes](./X-Cart_5.3.x/src/readme.txt)

Package overview: [./X-Cart_5.3.x/README.md](./X-Cart_5.3.x/README.md)

## Installation

For complete instructions, open the README inside the zip (or the linked docs above).

### X-Cart 5.3.x — Smart Screens v2

1. Download [xcart_5.3_ss2_module.zip](./X-Cart_5.3.x/xcart_5.3_ss2_module.zip).
2. Unzip into the X-Cart root, preserving folder structure (`classes/` and `skins/`).
3. Load `install.yaml` into the X-Cart database and re-deploy the store.
4. Admin → Store setup → Payment methods → add **PlugnPay SSv2**, enable it, and set the gateway account.

- Quick install: [X-Cart_5.3.x/INSTALL_SS2.txt](./X-Cart_5.3.x/INSTALL_SS2.txt)

## Usage

### Smart Screens v2 (X-Cart 5.3.x)

* Hosted checkout at `https://pay1.plugnpay.com/pay/`.
* X-Cart does **not** collect sensitive payment data at checkout.
* Customers complete payment on PlugnPay; the store is updated on return.
* Capture / void / refund are done in PlugnPay Merchant Admin.
* Compatible with X-Cart **5.3.x**. Initial release **2020-01-02**.

## Repository layout

```
shopping-cart-X-Cart/
  README.md
  .gitignore
  X-Cart_5.3.x/               # current (5.3.x) — Smart Screens v2
    README.md
    INSTALL_SS2.txt
    xcart_5.3_ss2_module.zip
    src/                      # overlay onto X-Cart root
```

## Support

Provided AS IS. See [PlugnPay docs](https://docs.plugnpay.com/) and the module README for integration details.
