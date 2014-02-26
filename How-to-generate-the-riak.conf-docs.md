Clone the Riak Enterprise repo:

    git clone https://github.com/basho/riak_ee
    cd riak_ee

Switch to the special branch:

    git checkout lp/special-docs-branch

Generate:

    ./rebar generate_docs

This will spit out a `riak-conf-table.html` file in the `/rel` directory.