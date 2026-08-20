# Provider is canonical; it is the bus between shells

Relay keeps a local working copy of Messages so the person can work without the network, but the Provider remains the authority on those Messages. There is no Relay server. Desktop and mobile therefore only share state that the Provider already stores (read, archive, labels, and the like). Features that need extra state on both shells (snooze, local tags) either encode it in the Provider or stay out of scope until we reopen a Relay sync service. Snooze is out of the v1 spec.
