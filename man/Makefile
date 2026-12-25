docs_dir := $(dir $(lastword $(MAKEFILE_LIST)))
top_dir := $(docs_dir)..
man_dir := $(top_dir)/man
ver := $(shell awk -F'"' '/^version =/{print $$2; exit}' $(top_dir)/Cargo.toml)

POD := $(wildcard $(docs_dir)*.pod)
MAN := $(patsubst $(docs_dir)%.pod,$(man_dir)/%.1.gz,$(POD))

.PHONY: all clean

all: $(MAN)

$(man_dir)/%.1.gz: $(docs_dir)%.pod
	pod2man -c 'User Commands' -r 'bobrippling/podsync $(ver)' $< | gzip > $@

clean:
	@rm -f $(MAN)

