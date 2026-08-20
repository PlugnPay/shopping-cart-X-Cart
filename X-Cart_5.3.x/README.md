# X-Cart v5.3.x — PlugnPay Payment Module

Package for X-Cart Shopping Cart **v5.3.x**. Smart Screens v2 hosted checkout (**PlugnPay SSv2**).

Install by overlaying `classes/` and `skins/` onto the X-Cart root, loading `install.yaml`, re-deploying, then enabling the method in admin.

## Choose a module

| | Smart Screens v2 |
|---|---|
| Download | [xcart_5.3_ss2_module.zip](./xcart_5.3_ss2_module.zip) |
| Source | [src/](./src/) |
| Checkout | Redirect → `https://pay1.plugnpay.com/pay/` hosted form |
| Card data on your server | No |
| PCI scope | Lower |
| Admin Capture / Void / Refund | No (use PlugnPay Admin) |
| Status | Current for X-Cart 5.3.x (initial release 2020-01-02) |

## Smart Screens v2

- Source: [src/](./src/)
- Download: [xcart_5.3_ss2_module.zip](./xcart_5.3_ss2_module.zip)
- Quick install: [INSTALL_SS2.txt](./INSTALL_SS2.txt)
- Vendor notes: [src/readme.txt](./src/readme.txt)
- Module major version: **5.3** (minor **0**)

Customers are sent to PlugnPay hosted billing. X-Cart does not collect card data. Set the PlugnPay gateway account in the payment method settings after the YAML load and store re-deploy.

### Requirements

- X-Cart **5.3.x**
- Ability to load YAML into the X-Cart database ([X-Cart SDK](https://devs.x-cart.com/getting_started/x-cart_sdk.html#loading-yaml-file))
- Store re-deploy after install
- HTTPS on the storefront is recommended (not required)

### Install steps

1. Download [xcart_5.3_ss2_module.zip](./xcart_5.3_ss2_module.zip) (or use `src/`).
2. Unzip into the X-Cart root so the files land at:
   - `classes/XLite/Module/PlugnPay/Payment/Main.php`
   - `classes/XLite/Module/PlugnPay/Payment/install.yaml`
   - `classes/XLite/Module/PlugnPay/Payment/Model/Payment/Processor/SS2Payment.php`
   - `skins/admin/modules/PlugnPay/Payment/config.twig`
3. Load `install.yaml` into the X-Cart database.
4. Re-deploy the store.
5. Admin → Store setup → Payment methods → Add payment method → search **PlugnPay** → add **PlugnPay SSv2**.
6. Set the method **Active** and enter the PlugnPay account username.

## Development layout

```
X-Cart_5.3.x/
  README.md
  INSTALL_SS2.txt
  xcart_5.3_ss2_module.zip
  src/                                # unzip onto X-Cart root
    readme.txt
    classes/XLite/Module/PlugnPay/Payment/
    skins/admin/modules/PlugnPay/Payment/
```
