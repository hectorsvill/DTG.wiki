# List of target platforms
```bash
PLATFORMS := windows/amd64 linux/amd64 darwin/amd64
```
# Output file name
```bash
OUTPUT_FILE := dir_tree.zip
```
# Temporary directory for binary files
```bash
TEMP_DIR := .bin
```
# Build the code for all target platforms and create the output file
```bash
build: $(PLATFORMS)
	zip -j $(OUTPUT_FILE) $(TEMP_DIR)/*
```
# Rule to build the code for a specific platform
```bash
$(PLATFORMS):
	$(eval GOOS=$(word 1,$(subst /, ,$@)))
	$(eval GOARCH=$(word 2,$(subst /, ,$@)))
	GOOS=$(GOOS) GOARCH=$(GOARCH) go build -o $(TEMP_DIR)/dir_tree-$(GOOS)-$(GOARCH)
```
# Create the temporary directory
```bash
$(TEMP_DIR):
	mkdir -p $(TEMP_DIR)
```

# Clean up the build artifacts
```bash
clean:
	rm -rf $(TEMP_DIR) $(OUTPUT_FILE)

.PHONY: build $(PLATFORMS) clean
```