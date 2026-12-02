.PHONY: generate_artifacts push_artifacts

ARTIFACT_SUBMISSION_URL ?= http://localhost:8080/artifacts

generate_artifacts:
	@printf 'generated artifact\n' > 123as.txt
	@printf 'generated artifact\n' > c.txt
	@printf 'generated artifact\n' > b.txt

push_artifacts: generate_artifacts
	@curl --fail --upload-file c.txt "$(ARTIFACT_SUBMISSION_URL)"
