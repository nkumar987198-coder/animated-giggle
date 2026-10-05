## Description

Please include a summary of the change and which issue is fixed. Include relevant motivation and context.

Fixes # (issue)

## Type of Change

Please delete options that are not relevant.

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Performance improvement
- [ ] Code refactor
- [ ] Documentation update
- [ ] Dependency update
- [ ] Security fix

## Checklist

### Code Quality
- [ ] My code follows the project's coding standards
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have run `pnpm lint` and fixed all issues
- [ ] I have run `pnpm typecheck` successfully

### Testing
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] Existing unit tests pass locally with my changes (`pnpm test`)
- [ ] I have considered edge cases and error scenarios
- [ ] I have tested the changes in a staging-like environment (if applicable)

### Security & Data Privacy
- [ ] My changes do not introduce any security vulnerabilities
- [ ] I have validated user input appropriately using class-validator / Zod schemas
- [ ] I have ensured PHI/PII data is properly encrypted or anonymized
- [ ] I have verified that audit logging is in place for sensitive operations
- [ ] My changes comply with HIPAA data handling requirements

### Migration & Database
- [ ] Any database schema changes are reflected in Prisma migrations
- [ ] I have considered backward compatibility for existing data
- [ ] Migrations are reversible (down-migration exists or is not needed)

## Impact Assessment

### Performance Impact
- [ ] No significant performance impact
- [ ] Minor performance impact (acceptable)
- [ ] Needs performance review before merging

### API Compatibility
- [ ] Backward compatible (no API changes)
- [ ] Non-breaking API extension (new optional fields/endpoints)
- [ ] Breaking API change (requires version bump and migration guide)

## Deployment Notes

### Required Environment Variables
- [ ] No new environment variables required
- [ ] New environment variables added (documented in .env.example)

### Configuration Changes
- [ ] No configuration changes needed
- [ ] Configuration changes documented

### Rollback Plan
How to roll back this change if needed:
- **Git revert**: Revert this PR commit
- **Docker**: Rollback to previous image tag
- **Database**: Run down migration if applicable
- **Estimated downtime**: [N/A / <1min / <5min / >5min]

## Reviewers
@healthos/backend-team

---

### Additional Information (Optional)
- Screenshots
- API request/response examples
- Related documentation links
- Performance benchmark results