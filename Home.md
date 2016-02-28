Welcome to the mini-meetup-2016-02-28 wiki!

* [Install Leiningen](http://leiningen.org/#install)
* [Install Node.js](https://github.com/nodesource/distributions)
* [Install noderepl plugin](https://github.com/bodil/cljs-noderepl)
* sudo apt-get install rlwrap
* follow instructions for [lein-mies-node](https://github.com/swannodette/mies-node-template)
* update dependencies:
```
(defproject hello-mies-world "0.1.0-SNAPSHOT"
  :description "FIXME: write this!"
  :url "http://example.com/FIXME"

  :dependencies [[org.clojure/clojure "1.6.0"]
                 [org.clojure/clojurescript "0.0-2755"]]

  :node-dependencies [[source-map-support "0.2.8"]]

  :plugins [[lein-cljsbuild "1.0.4"]
            [lein-npm "0.4.0"]]

  :source-paths ["src"]

  :cljsbuild {
    :builds [{:id "hello-mies-world"
              :source-paths ["src"]
              :compiler {
                :output-to "out/hello_mies_world.js"
                :output-dir "out"
                :target :nodejs
                :optimizations :none
                :source-map true}}]})
```
* rlwrap lein trampoline noderepl
