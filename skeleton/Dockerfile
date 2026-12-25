# renovate: datasource=github-releases depName=microsoft/ApplicationInsights-Java
ARG APP_INSIGHTS_AGENT_VERSION=3.7.11
ARG PLATFORM=""
# Application image

FROM ${{ values.acr_registry }}/base/java${PLATFORM}:25-distroless

COPY lib/applicationinsights.json /opt/app/
COPY build/libs/${{ values.product }}-${{ values.component }}.jar /opt/app/

EXPOSE ${{ values.http_port }}
CMD [ "${{ values.product }}-${{ values.component }}.jar" ]
