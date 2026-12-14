.PHONY: generate_artifacts push_artifacts

ARTIFACT_SUBMISSION_URL ?= http://artifact-submission.example/upload

generate_artifacts:
	@printf '%s\n' '123as artifact' > 123as.txt
	@printf '%s\n' 'c artifact' > c.txt
	@printf '%s\n' 'b artifact' > b.txt

push_artifacts:
	@test -f c.txt || { echo 'c.txt is missing; run make generate_artifacts first' >&2; exit 1; }
	@curl --fail --show-error --silent --upload-file c.txt "$(ARTIFACT_SUBMISSION_URL)"
