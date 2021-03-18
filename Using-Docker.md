
The Attack Range can also be run from a docker container that makes it easier to build a lab environment for adversary simulation & detection engineering research. This article describes tree different scenarios on how to use the container.

## Scenario 1: Standalone Docker

In this scenario, we don't pass any settings from our host computer and execute everything from docker

    [Host computer]
    $ docker pull splunk/attack_range
    $ docker run -it splunkj/attack_range

    [Docker container]
    # aws configure
    # python attack_range.py configuration
    # python attack_range.py build

## Scenario 2: Bring your own configuration

    [Host computer]
    $ docker pull splunk/attack_range
    $ docker run -it -v ${PWD}:/attack_range/config splunk/attack_range

    [Docker container]
    # python attack_range.py --config config/attack_range.conf

## Scenario 3: 

    [Host computer]
    $ docker pull splunk/attack_range
    $ docker run -it -v ~/.aws:/root/.aws -v ${PWD}:/attack_range/config mvelazco/attack_range

    [Docker container]
    # python attack_range.py --config config/attack_range.conf show