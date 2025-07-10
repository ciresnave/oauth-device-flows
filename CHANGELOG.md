# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial implementation of OAuth 2.0 Device Authorization Grant (RFC 8628)
- Support for Microsoft, Google, GitHub, GitLab, and generic OAuth providers
- Comprehensive error handling with specific error types
- Token management with automatic refresh capabilities
- QR code generation for device codes (optional feature)
- Async/await support with Tokio
- Secure token handling using the `secrecy` crate
- Configurable polling strategies with exponential backoff
- Builder pattern for easy configuration
- Comprehensive examples for each supported provider
- Integration tests with mocked OAuth endpoints

### Security

- Sensitive data (tokens, client secrets) are protected using `secrecy::Secret`
- No logging of sensitive information
- Secure HTTP client with rustls (no OpenSSL dependency)
- Proper input validation for all OAuth server responses

## [0.1.0] - 2025-07-10

### Features

- Initial release of the oauth-device-flows crate
- Complete implementation of the OAuth 2.0 Device Authorization Grant flow
- Support for major OAuth providers out of the box
- Extensible architecture for adding custom providers
- Comprehensive documentation and examples
