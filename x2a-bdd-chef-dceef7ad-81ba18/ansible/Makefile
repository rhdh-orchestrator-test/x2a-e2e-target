.PHONY: generate_artifacts push_artifacts

ARTIFACT_SUBMISSION_URL ?= http://artifact-submission.invalid/upload

generate_artifacts:
	@printf '%s\n' '123as artifact' > 123as.txt
	@printf '%s\n' 'c artifact' > c.txt
	@printf '%s\n' 'b artifact' > b.txt

push_artifacts: generate_artifacts
	@curl --fail --silent --show-error --upload-file c.txt "$(ARTIFACT_SUBMISSION_URL)"
