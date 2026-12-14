.PHONY: generate_artifacts push_artifacts

ARTIFACT_SUBMISSION_URL ?= http://localhost:8080/artifacts

generate_artifacts:
	@printf '' > 123as.txt
	@printf '' > c.txt
	@printf '' > b.txt

push_artifacts:
	@curl --fail --upload-file c.txt "$(ARTIFACT_SUBMISSION_URL)"
