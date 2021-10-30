# personalDNSFilter Additional hosts and wildcard rules

\* I will short to `pDNSF` here for quick understanding.

If you don't know what is pDNSF, you can check [repository](https://github.com/IngoZenz/personalDNSFilter) that made by [IngoZenz](https://github.com/IngoZenz).

It's actually intent to only work with "personalDNSFilter" app for read additional hosts that aim for blocking matched wildcard and entire domains regardless of any subdomains, unless you've manually unblocked or based on my decision that have enough proper reason for subjected to allow.

It's unlike generic hosts file and/or domain lists that you can update and/or recombine with, because the targeted app are also support wildcard blocking, but this should be loaded as user custom hosts, however.

There's no tools for recurring to update yet, you may need to regularly copy and update this file with your own way, futhurmore, you need to backup previous custom hosts list if you have anything existed before use as a replacement.

Since the pDNSF filter cannot load as remote rules, if you think I've overdone blocking something, try add "!" or "#" (w/o quote) in front of blocking rule to unblock or allow it manually, example below.

- `!google.co.th` This is an allowed rule, that's mean anything from 'google.co.th' can be bypassed, include subs.
  - For short example, `www.google.co.th` will be allowed due to whitelist entire domain.
- `#facebook.com` This will turn blocked rules as comment instead, other remote rules may still blocking if it have.

## FAQ (Probably)
> Coming soon!