# Security concerns

The main motto of Goldener is to consider data as gold. In addition, some user of Goldener could be teams manipulating data from final users keeping the data property. Thus minimizing the risk of data leak appears to be critical for the users of Goldener.

Goldener is designed to be fully hosted by its users without any missing features even in offline mode:
* It is fully designed to rely on tools accessible without licence cost or API call.
* It is fully designed to work offline after the first deployment.

# Speed optimization

Goldener is aiming be used on large scale data project. Extracting information or search from such dataset can be quite long depending on the targeted task.

## Key Information local persistence

One way to optimize the average speed of all features is to not compute multiple times the same operation to access a given information/property. Thus, Goldener is designed to leverage a local database storing the different key elements along the way. This database must allow to make search on every element inside it.

## Distributed by design

One way to optimize the time of a given feature is to distribute its computation on multiple devices. Thus, each Goldener feature is thought to leverage the whole available infrastructure provided by the user. This means as well that all features should be idempotent and the failures are handled taking distribution in consideration.

## Processing pipeline serialization

One way to optimize the average speed of a feature is to not initialize/train the same processing pipeline multiple times. Thus, in Goldener, all processing pipelines are must be serializable to be stored alongside the corresponding data.

# Adaptability

All Goldener's Features are designed to maximize the average speed of the different features (see [above](https://github.com/goldener-data/goldener/wiki/Design-principles#speed-optimization)). However, in order to allow users to maintain their own way to handle computation, the main function/method allowing to compute all feature must be as much as possible exposed publicly. For really important features, Goldener is even proposing some utilities allowing to run them fully without the Goldener constraints.

