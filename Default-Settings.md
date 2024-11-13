Most Shopdev options have a default value, which is set to allow for a "turnkey" configuration. 

## Javascript and Node

Shopdev uses the nodejs-18_x package by default. You can change it by adding `languages.javascript.package = lib.mkForce pkgs.nodejs_20;` to the end of your `devenv.nix` or `devenv.nix.local` file. You can search for your Node version on [search.nixos.org](https://search.nixos.org).

 