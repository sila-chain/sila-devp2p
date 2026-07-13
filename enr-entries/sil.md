# The "sil" ENR entry

This specification defines the "sil" ENR entry, which provides information
about the [sil capability] on a certain node.

## Entry Format

    entry-key   = "sil"
    entry-value = [[ forkHash, forkNext ]]

At this time, the "sil" entry is a single element list containing an [SIP-2124] fork ID
value. Please see the SIP for definitions of `forkHash` and `forkNext`.

In order to be compatible with future versions of this specifications, implementations
should ignore any additional list elements in `entry-value`.

## Change Log

### SIP-2124 (May 2019)

The initial version of the "sil" entry was proposed in [SIP-2124].

[sil capability]: ../caps/sil.md
[SIP-2124]: https://sips.sila.org/SIPS/sip-2124
