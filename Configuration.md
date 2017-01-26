Each snap may have a configuration that is managed by snapd. The configuration
can be get via `snap get <snap-name> <config-option>` from the commandline.

Options can also be set via `snap set <snap-name> <config-option>=<value>`.
When a option is set, the configuration hook in `meta/hooks/configure` of
the snap is called. The hook can be written in any language. A simple example
could look like this https://github.com/snapcore/snapd/blob/master/tests/lib/snaps/snapctl-hooks/meta/hooks/configure