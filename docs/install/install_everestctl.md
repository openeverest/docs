import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import CodeBlock from '@theme/CodeBlock';
import {everestctlVersion} from './_everestctl.js';

# Install everestctl

:::info[Important]

Installing `everestctl` is only necessary if you want to use it to install OpenEverest using `everestctl`; it is **not** required if you prefer to install OpenEverest with Helm.

:::

The download commands on this page fetch `everestctl` {everestctlVersion}. Its binaries are also on its <a href={`https://github.com/openeverest/openeverest/releases/tag/v${everestctlVersion}`}>release page</a>.

<Tabs>
<TabItem value="homebrew-macos-and-linux" label="Homebrew (macOS and Linux)">

The simplest way to install `everestctl` on macOS or Linux is via Homebrew. This works on both Apple Silicon and Intel CPUs.

1. Add the OpenEverest tap:

    ```sh
    brew tap openeverest/tap
    ```

2. Grant trust to the tap (Required for Homebrew 6.0+)

    ```sh
    brew trust openeverest/tap
    ```

3. Install `everestctl`:

    ```sh
    brew install everestctl
    ```

</TabItem>
<TabItem value="linux-and-wsl" label="Linux and WSL">

To install `everestctl` on Linux or WSL, run the following commands:

1. Download `everestctl` {everestctlVersion}.

    <CodeBlock language="sh">{`curl -sSL -o everestctl-linux-amd64 https://github.com/openeverest/openeverest/releases/download/v${everestctlVersion}/everestctl-linux-amd64`}</CodeBlock>

2. Install `everestctl` binary to /usr/local/bin/.

    ```sh
    sudo install -m 555 everestctl-linux-amd64 /usr/local/bin/everestctl
    ```

3. Remove `everestctl` binary to clean up.

    ```sh
    rm everestctl-linux-amd64
    ```         

</TabItem>
<TabItem value="macos-apple-silicon" label="macOS (Apple Silicon)">

To install `everestctl` on macOS with Apple Silicon, run the following commands:

1. Download `everestctl` {everestctlVersion} for Apple Silicon.

    <CodeBlock language="sh">{`curl -sSL -o everestctl-darwin-arm64 https://github.com/openeverest/openeverest/releases/download/v${everestctlVersion}/everestctl-darwin-arm64`}</CodeBlock>

2. Install `everestctl` binary to /usr/local/bin/.

    ```sh
    sudo install -m 555 everestctl-darwin-arm64 /usr/local/bin/everestctl
    ```
3. Remove `everestctl` binary to clean up

    ```sh
    rm everestctl-darwin-arm64
    ```

</TabItem>
<TabItem value="macos-intel-cpu" label="macOS (Intel CPU)">

To install `everestctl` on macOS with an Intel CPU, run the following commands:

1. Download `everestctl` {everestctlVersion} for Intel CPUs.

    <CodeBlock language="sh">{`curl -sSL -o everestctl-darwin-amd64 https://github.com/openeverest/openeverest/releases/download/v${everestctlVersion}/everestctl-darwin-amd64`}</CodeBlock>

2. Install `everestctl` binary to /usr/local/bin/.

    ```sh
    sudo install -m 555 everestctl-darwin-amd64 /usr/local/bin/everestctl
    ```

3. Remove `everestctl` to clean up.

    ```sh
    rm everestctl-darwin-amd64
    ```

</TabItem>
</Tabs>

## Next steps

Start by installing OpenEverest:

<span className="oe-button">[Install OpenEverest →](installEverest.md)</span>
