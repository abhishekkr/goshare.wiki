## Go Share
### is a time-machine written for state of any key-factor across a time-frame
#### just supports key:val data-point reference (also name-space, and w/o timestamp as well)
#### the main cog of this machine is "[leveldb](http://code.google.com/p/leveldb/)" and is written in "[GoLang](http://golang.org/)"
#### this is the engine to power bigger vehicles like [MomentDB](https://github.com/abhishekkr/momentdb)

```ASCII
                        __
   ____ _____     _____/ /_  ____ _________
  / __ `/ __ \   / ___/ __ \/ __ `/ ___/ _ \
 / /_/ / /_/ /  (__  ) / / / /_/ / /  /  __/
 \__, /\____/  /____/_/ /_/\__,_/_/   \___/
/____/

```

#### What's the idea?

A [TimeSeries DataStore](http://en.wikipedia.org/wiki/Time_series_database) i.e. a data store built especially for the need of key-value transactions within a time-frame. Particular use-case of tracking change of state for a particular factor over a period of time.

#### Why build one?

The requirement for FOSS datastore was to be
* built for timeseries _(not a common store with forced schema for it)_
* standalone _(simple to install/manage)_
* fast _(for data transaction)_

So it's easy to set-up and quick to dump data over. Most of the alternatives out there are either based off other components to be managed (also increasing up the hops, resource requirements, and more), some are commercial and some both.

Other popular datastores built specifically for time-series data are:

* [InfluxDB](http://influxdb.org/), looks good ...gotta checkout
* [Cube](http://square.github.io/cube/), uses MongoDB as backend ...uhhoh
* [GoCircuit Vena](http://www.gocircuit.org/vena.html), think it requires ZooKeeper ...will have to see
* [OpenTSDB](http://opentsdb.net/), defers to Hadoop's HBASE ...handle that
* [KairosDB](https://code.google.com/p/kairosdb/), like OpenTSDB with Cassandra as base ...again
* [Tempo-DB](https://tempo-db.com/) looks good, but *Commercial*
* [IBM Informix](http://www-01.ibm.com/software/data/informix/) & [Microsoft StreamInsight](http://msdn.microsoft.com/en-us/library/ee362541.aspx) been mentioned at places mainly for CEP, *Commerical* ...whatever MS|IBM

#### Doc|Guides|Articles

* [@ReadMe](https://github.com/abhishekkr/goshare/blob/master/README.md)

#### Go Share any data among the nodes. Over HTTP or ZeroMQ.

* GOShare eases up communication over HTTP GET param based interaction.
* ZeroMQ REQ/REP based quick synchronous communication model.

it's "go get"-able

``` go get "github.com/abhishekkr/goshare" ```

***

[![baby-gopher](https://raw2.github.com/drnic/babygopher-site/gh-pages/images/babygopher-badge.png)](http://www.babygopher.org)