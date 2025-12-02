<script setup>
import { ref, watch } from "vue";
import { useRoute } from "vue-router";
import { useQuery } from "vue-query";
import {
  getInstitucion,
  getPublicaciones,
  getEventos,
  getVideos,
  getGacetas,
} from "../api/institucionAPI";
import { CATEGORIAS } from "../types/types";
import BreadCrumbTwo from "../components/common/BreadCrumbTwo.vue";
import CourseTypeTwo from "../components/course/CourseTypeTwo.vue";
import ConfigColorIcon from "../utils/ConfigColorIcon"
import HeaderOne from "../components/header/HeaderOne.vue";
import FooterThree from "../components/footer/FooterThree.vue";

const title = ref("");
const route = useRoute();
const showPublicaciones = ref(false);
const showNoticias = ref(false);
const showServicios = ref(false);
const showEventos = ref(false);
const showVideos = ref(false);
const showGacetas = ref(false);
const showAuditorias = ref(false);

const { isLoading: isLoadingInstitucion, data: institucion } = useQuery(
  "institucion",
  getInstitucion
);
const { isLoading: isLoadingPublicaciones, data: publicaciones } = useQuery(
  "publicaciones",
  getPublicaciones
);
const { isLoading: isLoadingEventos, data: eventos } = useQuery("eventos", getEventos);
const { isLoading: isLoadingVideos, data: videos } = useQuery("videos", getVideos);
const { isLoading: isLoadingGacetas, data: gacetas } = useQuery("gacetas", getGacetas);

const updateTitle = () => {
  title.value = route.params.categoria;
  showPublicaciones.value = route.params.categoria === CATEGORIAS.PUBLICACIONES;
  showEventos.value = route.params.categoria === CATEGORIAS.EVENTOS;
  showVideos.value = route.params.categoria === CATEGORIAS.VIDEOS;
  showGacetas.value = route.params.categoria === CATEGORIAS.GACETAS;
  showAuditorias.value = route.params.categoria === CATEGORIAS.AUDITORIAS;
  showNoticias.value = route.params.categoria === CATEGORIAS.NOTICIAS;
  showServicios.value = route.params.categoria === CATEGORIAS.SERVICIOS;
};

const getGacetas_All = (gacetas) => {
  return gacetas.filter((g) => g.gaceta_tipo != CATEGORIAS.AUDITORIA_INTERNA);
};

const getAuditorias = (auditorias) => {
  return auditorias.filter((g) => g.gaceta_tipo === CATEGORIAS.AUDITORIA_INTERNA);
};

// FUNCIÓN CLAVE: Añade contenido estático a auditorías
const getAuditoriasConEstatico = (gacetas) => {
  // Filtrar auditorías reales (ambos tipos)
  const auditoriasReales = gacetas.filter((g) =>
    g.gaceta_tipo === CATEGORIAS.AUDITORIA_INTERNA ||
    g.gaceta_tipo === "UPEA"
  );

  // Crear 2 ítems estáticos
  const itemsEstaticos = [
    // PRIMER CONTENIDO ESTÁTICO (original)
    {
      gaceta_id: 99999,
      gaceta_titulo: "AUDITORIA RESUMEN EJECUTIVO 039/2025",
      gaceta_fecha: "2025-12-01T00:00:00-04:00",
      gaceta_estado: 1,
      gaceta_tipo: "AUDITORIA",
      gaceta_documento: "/stc/audit/UPEA.DAI.INF.N° 39-2025 - RESUMEN EJECUTIVO.pdf",
      esContenidoEstatico: true,
      esGuia: true
    },
    // SEGUNDO CONTENIDO ESTÁTICO
    {
      gaceta_id: 99998,
      gaceta_titulo: "AUDITORIA RESUMEN EJECUTIVO 028/2025",
      gaceta_fecha: "2025-12-02T00:00:00-04:00",
      gaceta_estado: 1,
      gaceta_tipo: "AUDITORIA",
      gaceta_documento: "/stc/audit/RESUMEN EJECUTIVO UPEA.DAI.INF.N°028-2025.pdf",
      esContenidoEstatico: true,
      esManual: true
    }
  ];

  // Insertar después de la primera auditoría real
  if (auditoriasReales.length > 0) {
    return [
      auditoriasReales[0],
      ...itemsEstaticos,  // Los 2 contenidos estáticos
      ...auditoriasReales.slice(1)
    ];
  }

  return auditoriasReales;
};

const getPublicaciones_All = (publicaciones) => {
  return publicaciones.filter(
    (s) =>
      s.publicaciones_tipo != CATEGORIAS.NOTICIA &&
      s.publicaciones_tipo != CATEGORIAS.SERVICIO
  );
};

const getNoticias = (noticias) => {
  return noticias.filter((s) => s.publicaciones_tipo === CATEGORIAS.NOTICIA);
};

const getServicios = (servicios) => {
  return servicios.filter((s) => s.publicaciones_tipo === CATEGORIAS.SERVICIO);
};

updateTitle();
watch(
  () => route.params.categoria,
  () => { updateTitle(); }
);
</script>

<template>
  <div id="main-wrapper" class="main-wrapper" v-if="!isLoadingInstitucion">
    {{ ConfigColorIcon(institucion, title) }}
    <HeaderOne :institucion="institucion" :showHeaderTop="true" />
    <BreadCrumbTwo :title="title" :institucion="institucion" />

    <div class="edu-course-area course-area-1 gap-tb-text">
      <div class="container">
        <div class="edu-sorting-area">
          <div class="sorting-left">
            <h6 class="showing-text" v-if="showPublicaciones && !isLoadingPublicaciones">
              {{ getPublicaciones_All(publicaciones).length }} Publicaciones
            </h6>
            <h6 class="showing-text" v-if="showServicios && !isLoadingPublicaciones">
              {{ getServicios(publicaciones).length }} Servicios
            </h6>
            <h6 class="showing-text" v-if="showNoticias && !isLoadingPublicaciones">
              {{ getNoticias(publicaciones).length }} Noticias
            </h6>
            <h6 class="showing-text" v-if="showEventos && !isLoadingEventos">
              {{ eventos.length }} Eventos
            </h6>
            <h6 class="showing-text" v-if="showVideos && !isLoadingVideos">
              {{ videos.length }} Videos
            </h6>
            <h6 class="showing-text" v-if="showGacetas && !isLoadingGacetas">
              {{ getGacetas_All(gacetas).length }} Gacetas
            </h6>
            <h6 class="showing-text" v-if="showAuditorias && !isLoadingGacetas">
              {{ getAuditoriasConEstatico(gacetas).length }} Auditorías (incluye guía)
            </h6>
          </div>
          <div class="sorting-right">
            <div class="layout-switcher">
              <label>Grid</label>
              <ul class="switcher-btn">
                <li><router-link :to="`/Recursos/${title}`" class="active"><i class="icon-53"></i></router-link></li>
                <li><router-link :to="`/RecursosList/${title}`"><i class="icon-54"></i></router-link></li>
              </ul>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE PUBLICACIONES -->
        <div v-if="showPublicaciones">
          <div v-if="isLoadingPublicaciones">Cargando datos de publicaciones...</div>
          <div v-else>
            <div v-if="getPublicaciones_All(publicaciones).length === 0" class="alert alert-info">
              No hay publicaciones disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(publicacion, index) in getPublicaciones_All(publicaciones)"
                :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.PUBLICACIONES"
                  :item="publicacion" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE SERVICIOS -->
        <div v-if="showServicios">
          <div v-if="isLoadingPublicaciones">Cargando datos de servicios...</div>
          <div v-else>
            <div v-if="getServicios(publicaciones).length === 0" class="alert alert-info">
              No hay servicios disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(publicacion, index) in getServicios(publicaciones)" :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.SERVICIOS" :item="publicacion" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE NOTICIAS -->
        <div v-if="showNoticias">
          <div v-if="isLoadingPublicaciones">Cargando datos de noticias...</div>
          <div v-else>
            <div v-if="getNoticias(publicaciones).length === 0" class="alert alert-info">
              No hay noticias disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(publicacion, index) in getNoticias(publicaciones)" :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.NOTICIAS" :item="publicacion" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE EVENTOS -->
        <div v-if="showEventos">
          <div v-if="isLoadingEventos">Cargando datos de eventos...</div>
          <div v-else>
            <div v-if="eventos.length === 0" class="alert alert-info">
              No hay eventos disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(evento, index) in eventos" :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.EVENTOS" :item="evento" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE VIDEOS -->
        <div v-if="showVideos">
          <div v-if="isLoadingVideos">Cargando datos de videos...</div>
          <div v-else>
            <div v-if="videos.length === 0" class="alert alert-info">
              No hay videos disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(video, index) in videos" :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.VIDEOS" :item="video" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE GACETAS -->
        <div v-if="showGacetas">
          <div v-if="isLoadingGacetas">Cargando datos de gacetas...</div>
          <div v-else>
            <div v-if="getGacetas_All(gacetas).length === 0" class="alert alert-info">
              No hay gacetas disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(gaceta, index) in getGacetas_All(gacetas)" :key="index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.GACETAS" :item="gaceta" />
              </div>
            </div>
          </div>
        </div>

        <!-- BLOQUE DE AUDITORÍAS CON CONTENIDO ESTÁTICO -->
        <div v-if="showAuditorias">
          <div v-if="isLoadingGacetas">Cargando datos de gacetas...</div>
          <div v-else>
            <div v-if="getAuditoriasConEstatico(gacetas).length === 0" class="alert alert-info">
              No hay auditorías disponibles.
            </div>
            <div v-else class="row g-5">
              <div class="col-md-6 col-lg-4" v-for="(gaceta, index) in getAuditoriasConEstatico(gacetas)"
                :key="gaceta.gaceta_id || 'estatico-' + index">
                <CourseTypeTwo extraClass="course-box-shadow" :categoria="CATEGORIAS.AUDITORIAS" :item="gaceta" />
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>

    <FooterThree :institucion="institucion" />
  </div>
</template>