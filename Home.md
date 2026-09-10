# Accordions
**May also be known as:**
Arrow toggle, collapsible sections, disclosure, expander

## Overview
Accordions expand and collapse sections of content.
There are 2 types of accordions available in the Design System, single action accordions and accordion groups.

## Single action accordion
A singular method of expanding and collapsing a piece of content with a title. These are best used for transcripts of videos, or for references at the footer of an article.



    <!--
      Light:  <div class="qld__accordion-group">
      Dark:   <div class="qld__accordion-group qld__accordion-group--dark">
    -->
    <section class="qld__body">
      <div class="container-fluid">
        <div class="qld__accordion-group" id="Signle-action--example-1">
          <div class="qld__accordion">
            <h2 id="section__accordion-heading-2" tabindex="-1">
                    <button class="qld__accordion__title js-qld__accordion qld__accordion--closed"
                        aria-controls="Light-Example_1" aria-expanded="false" type="button">
                        Accordion heading 1
                        <svg class="qld__icon qld__icon--md qld__icon qld__icon--md qld__accordion__icon" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                            <use href="./?a=169317:dist/mysource_files/img/QLD-icons.svg#chevron-up"></use>
                        </svg>
                    </button>
                </h2>
        
                <div class="qld__accordion__body qld__accordion--closed" id="Light-Example_1">
                    <div class="qld__accordion__body-wrapper">
                        Here <a href="#url">is</a> some accordion content
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section class="qld__body qld__body--dark">
    <div class="container-fluid">
        <div class="qld__accordion-group qld__accordion-group--dark" id="Signle-action--example-2">
            <div class="qld__accordion">
                <h2 id="section__accordion-heading-3" tabindex="-1">
                    <button class="qld__accordion__title js-qld__accordion qld__accordion--closed"
                        aria-controls="Dark-Example_1" aria-expanded="false" type="button">
                        Accordion heading 1
                        <svg class="qld__icon qld__icon--md qld__icon qld__icon--md qld__accordion__icon" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                            <use href="./?a=169317:dist/mysource_files/img/QLD-icons.svg#chevron-up"></use>
                        </svg>
                    </button>
                </h2>
        
                <div class="qld__accordion__body qld__accordion--closed" id="Dark-Example_1">
                    <div class="qld__accordion__body-wrapper">
                        Here <a href="#url">is</a> some accordion content
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>`