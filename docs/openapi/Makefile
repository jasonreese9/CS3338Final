# -*- mode: makefile -*-
# Generates openapi-v*.mmd from openapi-v*.yaml, then renders it to a .png, .svg and .pdf
# using the mermaid rules in config.mk.
# openapi-v*.yaml is the API specification and is not built.
# Relative include so this works in paths containing spaces.
# Derived from the yaml specs (which always exist) rather than a wildcard on
# .mmd, since the generated .mmd may be missing. Must be set before the include.
MMD_FILES := $(patsubst %.yaml,%.mmd,$(wildcard openapi-v*.yaml))
include ../../config.mk

# api.mmd is generated from the specification with the Python standard library only.
PYTHON ?= python3.14

openapi-%.mmd: openapi-%.yaml openapi_to_mermaid.py
	$(PYTHON) openapi_to_mermaid.py $< $@
