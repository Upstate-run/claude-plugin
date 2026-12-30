# Changelog

## 0.4.3

The investigate-alert skill can now suggest a change to your code or configuration, as a draft pull request you review.

## 0.4.2

The verify-deploy skill reads receipts for watched container groups deployed without Kamal.

## 0.4.1

The verify-deploy skill says when a deploy was only reported by its workflow, and does not call it verified.

## 0.4.0

Use `deploy-app` to deploy an app with Kamal to a server you already have and check the Upstate deployment receipt.

Use `fix-error` to reproduce a reported error in a local test, prepare a fix and check for new occurrences after a verified deploy.

## 0.3.1

Adds the Upstate mark to the Codex plugin listing and composer.

## 0.3.0

Adds the Upstate plugin for Codex with the shared verification and alert investigation skills and the existing read-only Upstate MCP connection. Supports the Upstate marketplace in both Claude Code and Codex.

## 0.2.1

The verify-deploy skill identifies the requested deployment's receipt and keeps that receipt ID fixed while waiting. It reports missing evidence when the receipt cannot be identified or becomes unavailable.

## 0.2.0

The skills start from one call that gathers an alert's, receipt's, audit finding's or Needs attention item's evidence, including earlier occurrences and whether it is still current.

## 0.1.0

First release: the Upstate connection for Claude Code, plus skills to verify a deploy and investigate an alert.
