# action-vdo-render

Render runner only. A desktop app uploads a packed [HyperFrames](https://www.npmjs.com/package/hyperframes)
composition as a temporary release, starts `.github/workflows/render.yml`, downloads the finished MP4 and
then deletes the release and the workflow run. There is no application code and there are no secrets here.
