# Release Creation Guide

## Previous Issue
Previously, due to a shallow clone in the repository, it was not possible to create new releases.

## Solution
This issue has been resolved, and you can now create new releases.

## How to Create a New Release?

### Method 1: Via GitHub Web Interface

1. Go to your repository page on GitHub
2. Click on the "Releases" tab
3. Click on "Create a new release" or "Draft a new release" button
4. Create a new tag (e.g., `v1.0.0`)
5. Enter the release title and description
6. Click "Publish release"

### Method 2: Via Command Line

```bash
# Create a new tag
git tag -a v1.0.0 -m "First version"

# Push the tag to GitHub
git push origin v1.0.0

# Or push all tags
git push origin --tags
```

Then you can create the release for this tag from the GitHub web interface.

## Important Notes

- Use semantic versioning (e.g., v1.0.0, v1.1.0, v2.0.0)
- Write a meaningful message for each tag
- In the release description, mention important changes
- You can attach binary files or additional resources to the release

## Additional Resources

- [GitHub Docs: Managing releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [Semantic Versioning](https://semver.org/)
