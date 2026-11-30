.PHONY: generate_artifacts push_artifacts

ARTIFACT_SUBMISSION_URL ?= http://localhost:8080/artifacts

# Generate the custom BDD artifacts required by the migration workflow.
generate_artifacts:
	printf '%s\n' '123as' > 123as.txt
	printf '%s\n' 'c' > c.txt
	printf '%s\n' 'b' > b.txt

# Upload the c artifact to the configured submission endpoint.
push_artifacts: generate_artifacts
	curl --fail --silent --show-error --upload-file c.txt "$(ARTIFACT_SUBMISSION_URL)"
