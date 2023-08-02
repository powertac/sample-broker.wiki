# Configuring the behavior of the Sample Broker

As of the 1.9.0 release, the broker design offers some basic parameter configuration. If the Sample Broker is to become a useful tool for experiments, it needs to be more configurable, in order to allow treatments to be distinguished by configuration rather than by code versions as was done with the MinneTAC system.

## Configuring the set and timing of offered tariffs

The 1.9.0 broker contains a method `PortfolioManagerService.improveTariffs()` in which new hardcoded tariffs are offered at hardcoded times during a sim run. So if we want to configure this behavior, we would need to specify timing and content of tariff offerings in a configuration file.